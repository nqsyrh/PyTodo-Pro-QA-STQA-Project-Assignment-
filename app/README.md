# Application under test

Copy the **unmodified** PyTodo Pro supplied by the lecturer into this folder:

```
app/
  app.py          (482 lines, Flask 3.0.3)
  helpers.py      (75 lines)
  templates/      (6 Jinja2 templates)
  static/
  requirements.txt
```

Do **not** edit these files. We are an independent QA team. Tests load the app and point it at a temporary database (see `qa_support.load_app`). If the app keeps its database somewhere unusual, tell the fixture in `qa_config.py` (`DB_MODULE_ATTRS`, `DB_INIT_FUNCS`), not in the app.
