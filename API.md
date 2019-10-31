## Run a graph 

```
GET /graphs/<id>/run
```

This will run the graph and return the generated text (as plain text)

### Formats
* **Plain text** (default)
  ```
  GET /graphs/<id>/run/json/text
  ```

* **JSON**
  ```
  GET /graphs/<id>/run/json
  ```

* **HTML**
  ```
  GET /graphs/<id>/run/html
  ```