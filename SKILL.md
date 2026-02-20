---
name: plinth
description: "Build and modify Plinth APIs — a minimalist Rack framework that routes solely from OpenAPI specs. Use when creating, extending, or modifying Plinth operations, OpenAPI specs, config.ru files, or debugging Plinth routing/validation issues."
---

# Plinth

Build and modify APIs powered by Plinth — OpenAPI spec in, Rack app out.

## When to Use

Use this skill when the user wants to:

- Create a new Plinth API or add endpoints to an existing one
- Write or modify Operation classes
- Edit an OpenAPI spec that drives Plinth routing
- Debug routing, parameter, validation, or response issues
- Set up `config.ru`, middleware, or subclassed Plinth apps
- Understand Plinth's autoloading, naming conventions, or callback system

## Architecture

An OpenAPI YAML file is the single source of truth for routes. Plinth compiles it into a Rack routing tree with Committee request validation. Each `operationId` maps 1:1 to an Operation class resolved by naming convention.

```
project/
├── config.ru                     # run Plinth.api("openapi.yml")
├── openapi.yml                   # routes + validation schemas
└── operations/                   # one file per operationId
    ├── list_pets.rb
    ├── show_pet.rb
    └── pets/                     # nested layout (optional)
        └── toys/
            └── list_pet_toys.rb
```

## Naming Conventions (Critical)

These are **deterministic** — never deviate.

| operationId (camelCase) | Class (PascalCase) | File (snake\_case) |
|---|---|---|
| `listPets` | `ListPets` | `list_pets.rb` |
| `showPetToy` | `ShowPetToy` | `show_pet_toy.rb` |
| `healthCheck` | `HealthCheck` | `health_check.rb` |
| `createPet` | `CreatePet` | `create_pet.rb` |

### Autoload Resolution (first match wins)

For `operationId: "showPetToy"` on path `/pets/{petId}/toys/{toyId}`:

1. **Nested:** `operations/pets/toys/show_pet_toy.rb` → `Namespace::Pets::Toys::ShowPetToy`
2. **Flat:** `operations/show_pet_toy.rb` → `Namespace::ShowPetToy`

The namespace defaults to `Plinth::Operations` (or `MyApp::Operations` if `MyApp < Plinth`).

## Adding an Endpoint — Checklist

Follow this **exact order** every time:

1. **Add the path + method + `operationId` to `openapi.yml`**
   - Include parameters, request body schema, and response schemas
   - Use OpenAPI 3.0.x
   - Every endpoint **must** have an `operationId`

2. **Create the Operation file** following the naming convention
   - File goes in `operations/` next to the spec (or nested by path segments)
   - Subclass `Plinth::Operation`
   - Implement `#call`

3. **Verify the wiring** — Plinth will raise `MissingHandlersError` at boot if any `operationId` lacks a handler

### Minimal OpenAPI Endpoint

```yaml
paths:
  /pets/{petId}:
    get:
      operationId: showPet
      summary: Show a specific pet
      parameters:
        - name: petId
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: A pet
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                  name:
                    type: string
                required:
                  - id
                  - name
```

### Corresponding Operation

```ruby
# frozen_string_literal: true

module Plinth::Operations
  class ShowPet < Plinth::Operation
    def call
      pet = Pet.find(params["petId"])
      halt 404, { error: "not found" } unless pet
      { id: pet.id, name: pet.name }
    end
  end
end
```

## Operation API Reference

### Instance Methods

| Method | Returns | Notes |
|---|---|---|
| `params` | `Hash` (string keys) | Merged path + query + body. Validated by Committee in the full stack. Falls back to naive Rack parsing outside it. |
| `request` | `Rack::Request` | Full Rack request object |
| `env` | `Hash` | Raw Rack env |
| `halt(status)` | throws | Body defaults to HTTP status text |
| `halt(status, string)` | throws | String body |
| `halt(status, hash_or_array)` | throws | JSON body |

### Return Value → Response

| Return value | HTTP response |
|---|---|
| `Hash` or `Array` | `200`, `application/json` |
| `String` | `200`, `text/plain` |
| `nil` | `204`, empty body |
| `[status, headers, body]` (Rack triplet) | Passthrough |

### Callbacks

```ruby
class ShowPet < Plinth::Operation
  before :authenticate
  before :load_pet, if: :signed_in?
  after  :log_access

  skip_before :inherited_callback  # opt out of parent's callback

  def call
    { id: @pet.id, name: @pet.name }
  end

  private

  def authenticate
    halt 401 unless request.get_header("HTTP_AUTHORIZATION")
  end

  def load_pet
    @pet = Pet.find(params["petId"])
    halt 404 unless @pet
  end

  def log_access = AuditLog.record(params["petId"])
end
```

Callback forms:
```ruby
before :method_name                          # always runs
before :method_name, if: :predicate?         # conditional
before :method_name, unless: :predicate?     # inverted conditional
before(if: -> { params["admin"] }) { ... }   # block + condition
after  :method_name                          # runs after #call (skipped on halt)
skip_before :inherited_method                # opt out
skip_after  :inherited_method
```

Callbacks are inherited (parent first). A `halt` anywhere aborts the chain.

## Plinth.api Options

```ruby
Plinth.api(
  "openapi.yml",
  namespace: MyModule,            # default: Plinth::Operations
  operations_dir: "path/to/ops",  # default: operations/ next to spec
  overrides: { "opId" => handler }, # explicit handler (must respond to .to_proc)
  validate_responses: false,      # true for dev/test response validation
)
```

### Middleware & Mounting

```ruby
# config.ru — bare minimum
run Plinth.api("openapi.yml")

# With middleware
run Plinth.api("openapi.yml") { use Rack::Deflater }

# Subclassed
class MyApp < Plinth; end
run MyApp.api("openapi.yml")  # operations under MyApp::Operations

# In Rails routes
mount Plinth.api("lib/api/openapi.yml")

# Proc overrides (anything responding to .to_proc)
run Plinth.api("openapi.yml", overrides: {
  "health" => ->(_env) { "ok" }
})
```

## Env Keys (available in Operation via `env`)

| Key | Value |
|---|---|
| `plinth.operation_id` | Matched operationId string |
| `plinth.path_pattern` | OpenAPI path template, e.g. `/pets/{petId}` |
| `plinth.path_params` | Hash of extracted path parameters |
| `plinth.params` | Committee-validated merged params |

## Common Patterns

### Error Handling with Halt

```ruby
def call
  halt 400, { error: "name required" } unless params["name"]
  halt 409, { error: "already exists" } if Pet.exists?(name: params["name"])
  pet = Pet.create!(name: params["name"])
  [201, { "content-type" => "application/json" }, [pet.to_json]]
end
```

### Shared Authentication via Inheritance

```ruby
class AuthenticatedOperation < Plinth::Operation
  before :authenticate

  private

  def authenticate
    halt 401 unless request.get_header("HTTP_AUTHORIZATION")
  end
end

class ListSecrets < AuthenticatedOperation
  def call
    Secret.all.map { { id: it.id, name: it.name } }
  end
end

class PublicHealth < AuthenticatedOperation
  skip_before :authenticate

  def call
    { status: "ok" }
  end
end
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `MissingHandlersError` at boot | operationId in spec has no matching class | Create the Operation file with correct naming |
| `InvalidHandlersError` at boot | Handler doesn't respond to `.to_proc` | Ensure class inherits `Plinth::Operation` or is a Proc/lambda |
| 404 on a defined route | Spec path doesn't match request | Check path template in openapi.yml |
| 422 from Committee | Request doesn't match spec schema | Verify parameters/body match the OpenAPI schema definitions |
| Params empty in Operation | Running outside full stack without JSON body | Check `content-type` header is set; body is valid JSON |
