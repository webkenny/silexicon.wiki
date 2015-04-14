Taking a cue from the great book [Building APIs You Won't Hate](http://leanpub.com/build-apis-you-wont-hate) by Phil Sturgeon, this is a quick little roadmap of our intended app. This should not make sense to you and is likely to be significantly different from the end product.

## Endpoints
### Words
- Create `WordController::create('words')`
- Read `WordController::show('words/{id}')`
- Update `WordController::update('words/{id}')`
- Delete `WordController::delete('words/{id}')`
- List `WordController::list('words')`
    -- Search using a regular expression
    -- Paginate, even!

## Code
- `WordController`

