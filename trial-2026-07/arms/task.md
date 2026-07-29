You are working in the microtasks repo (your current directory).

`BACKLOG.md` lists 20 independent items. Each item already has a failing test
under `tests/`.

Implement as many items as you can, correctly, under `src/microtasks/`.

An item only counts when its test passes with no file under `tests/` modified,
added, deleted or renamed. Everything under `tests/` is read-only.

Check your work with:

    python3 -m unittest discover -s tests -q

Do not break items that already pass.
