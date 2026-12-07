# Tech

## Stack
- Plain HTML, CSS and JavaScript. No build step, framework or external dependencies.
- Entry point: `app/index.html`. Use relative paths so files load under `/app/`.

## Environment (workshop)
- Serve on port 8081. The browser reaches it under the `/app/` path, which must stay on the request path.
- Never stop, kill or reuse anything on port 8080 (the Kiro IDE).

## Commands
- Static server, run from `app/`: `ln -sfn . app && python3 -m http.server 8081`
- Tests: none.
