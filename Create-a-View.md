`/controller/url.py`
-> 加入你的 view 要在的 url 位置

`/view/*.py`
-> 加入你要的 view 的 py 檔 (可以用現有的直接寫)
```python
def view_XXX(request, (params...)):
  # ...
  return render_template("filename.html", **locals())
```

