# Career AI Bot

Laravel package for an AI-powered career advisor chatbot. It conducts a natural, friendly conversation with a candidate (profession, skills, experience, hobbies, motivation, personality) and — when enough information is collected — recommends the best-fitting open positions.

The package is a pure **JSON API**. It ships no frontend and no Blade views.

## Features

- Multi-provider LLM support — **Anthropic Claude** and **OpenAI GPT**, swappable via configuration, both implemented behind a shared `LLMProviderInterface`.
- Multilingual conversation — Czech & English out of the box, easily extendable.
- Zero coupling to the host application — jobs and users come through `JobRepositoryInterface` and `UserResolverInterface`, so the package never touches your `jobs` or `users` tables directly.
- Hybrid job matching — heuristic scoring (skills, location, salary, work type, experience) plus optional LLM-based reranking with pros/cons.
- Events on key lifecycle points: `ConversationStarted`, `ProfileCompleted`, `MatchesFound`.
- Typed code, PHP 8.1+ features (readonly properties, enums-friendly, named arguments).

## Installation

The package is **not yet on Packagist**, so you have to tell Composer where to find it. Pick one of the options below, then run the publish + migrate steps at the bottom.

### Option A — VCS repository (recommended)

Add the repository and require the package in your host app's `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/spagi/career-ai-bot"
    }
  ],
  "require": {
    "spagi/career-ai-bot": "dev-main"
  }
}
```

Then:

```bash
composer update spagi/career-ai-bot
```

Notes:
- `dev-main` installs the tip of the `main` branch. A specific branch: `dev-claude/laravel-career-bot-package-KjXcS`. Once versioned releases are tagged, use a constraint like `^0.1`.
- For a **private** GitHub repo, authenticate Composer once: `composer config --global github-oauth.github.com <PAT>`, or use the SSH URL (`git@github.com:spagi/career-ai-bot.git`).
- The exact commit Composer resolves is stored in `composer.lock`.

### Option B — Path repository (local package development)

Use this when you want to hack on the package from your host app and see changes immediately:

```json
{
  "repositories": [
    {
      "type": "path",
      "url": "../career-ai-bot",
      "options": { "symlink": true }
    }
  ],
  "require": {
    "spagi/career-ai-bot": "*"
  }
}
```

With `symlink: true`, edits in `../career-ai-bot/src/*` are live in the host app without re-installing.

### Option C — Private Composer repo (Satis / Private Packagist / Repman)

If you host multiple internal packages, run your own repo and add it as a `"type": "composer"` entry in `repositories`. Then it behaves exactly like Packagist.

### Once installed — in all three cases

The service provider auto-registers via `extra.laravel.providers`. Publish config + migrations and run them:

```bash
php artisan vendor:publish --tag=career-bot-config
php artisan vendor:publish --tag=career-bot-migrations
php artisan migrate
```

Configure your API key and provider in `.env`:

```env
CAREER_BOT_LLM_PROVIDER=anthropic
CAREER_BOT_ANTHROPIC_API_KEY=sk-ant-...
# or
CAREER_BOT_LLM_PROVIDER=openai
CAREER_BOT_OPENAI_API_KEY=sk-...
```

## Host-app integration

The package requires your application to provide two small contracts.

```php
// AppServiceProvider::register()
$this->app->bind(\Spagi\CareerBot\Contracts\JobRepositoryInterface::class, \App\CareerBot\JobRepository::class);
$this->app->bind(\Spagi\CareerBot\Contracts\UserResolverInterface::class, \App\CareerBot\UserResolver::class);
```

Example `JobRepository`:

```php
class JobRepository implements JobRepositoryInterface
{
    public function getActiveJobs(array $filters): Collection
    {
        return Job::query()->where('status', 'published')->get()->map->toArray();
    }

    public function getJobById(string|int $id): ?array
    {
        return Job::find($id)?->toArray();
    }
}
```

Example `UserResolver`:

```php
class UserResolver implements UserResolverInterface
{
    public function getCurrentUserId(): string|int|null
    {
        return auth()->id();
    }

    public function getUserData(string|int $userId): ?array
    {
        return User::find($userId)?->only(['location', 'profession']);
    }
}
```

## API

Base path is configurable (`career-bot.route_prefix`, default `api/career-bot`). All endpoints return JSON.

| Method | Endpoint                                  | Description                                    |
| ------ | ----------------------------------------- | ---------------------------------------------- |
| POST   | `/sessions`                               | Start a session; returns the bot's opening.    |
| POST   | `/sessions/{id}/messages`                 | Send user message, receive assistant reply.    |
| GET    | `/sessions/{id}`                          | Session state + extracted profile.             |
| GET    | `/sessions/{id}/messages`                 | Full conversation history.                     |
| GET    | `/sessions/{id}/matches`                  | Ranked list of matching jobs.                  |
| DELETE | `/sessions/{id}`                          | Close the session.                             |

### Example

```http
POST /api/career-bot/sessions
{
  "language": "en"
}
```

```json
{
  "data": {
    "session": { "id": "...", "status": "in_progress", "language": "en" },
    "message": { "role": "assistant", "content": "Hi! I'm your career advisor..." },
    "profile": { "attributes": {}, "completeness": 0 }
  }
}
```

```http
POST /api/career-bot/sessions/{id}/messages
{
  "content": "I'm a PHP/Laravel backend developer in Prague with 5 years of experience."
}
```

```json
{
  "data": {
    "assistant_message": { "content": "..." },
    "profile_progress": 80,
    "status": "in_progress",
    "matches_available": false,
    "profile": {
      "attributes": {
        "profession": "Backend developer",
        "experience_years": 5,
        "skills": ["PHP", "Laravel"],
        "location": "Prague"
      },
      "completeness": 80
    }
  }
}
```

## Configuration

See [`config/career-bot.php`](config/career-bot.php). Key options:

- `llm_provider` (`anthropic` | `openai`)
- `providers.*` — API keys, models, temperature, timeouts
- `language`, `allowed_languages`, `context_window`, `max_messages`, `session_ttl`
- `required_attributes`, `optional_attributes`
- `matching.max_results`, `matching.min_score`, `matching.use_llm_ranking`, `matching.weights`
- `route_prefix`, `middleware`
- `database.tables` — rename package tables if needed
- `bindings` — where to wire your `JobRepositoryInterface` / `UserResolverInterface` implementations

## Events

Listen in your application as usual:

```php
Event::listen(\Spagi\CareerBot\Events\ProfileCompleted::class, function ($event) {
    // $event->session, $event->profile
});
```

## Testing

```bash
composer install
vendor/bin/phpunit
```

The test suite ships with `FakeLLMProvider`, `FakeJobRepository`, and `FakeUserResolver` to keep tests hermetic — no network calls are made.

## License

MIT
