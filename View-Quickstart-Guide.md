# Getting Started with Views

- [schema.json](#schema)
- [View Entity](#view-entity)
- [config.json](config)
- [browser.json](browser-config)

## Schema

```javascript
{
  "Apex": {
    "Entity": "CustomView.js",
    "$Setup": "Setup"
  }
}
```

## View Entity

```javascript
(function CustomView() {
  class CustomView {
    Setup(com, fun) {
      this.super(com, (err, cmd) => {
        this.Vlt.text = $(document.createElement('p'));
        this.Vlt.text.html('Hello Views!');
        fun(null, com);
      });
    }
    Render(com, fun) {
      // detaching the children is just customary.
      // be sure to properly remove children if need be
      // otherwise you'll have memory leak
      this.Vlt.div.children().detach();
      this.Vlt.div.append(this.Vlt.text);
      this.super(com, (err, cmd) => {
        fun(null, com);
      });
    }
  }

  return Viewify(CustomView);

})();
```

## Config

```javascript
{
  "xGraph": "{xGraph}",
  "Modules": {
    "Nexus": {
      "Module": "xGraph:Nexus/Nexus"
    },
    "Server": {
      "Module": "xGraph:Web/Server",
      "Par": {
        "Url": "Index",
        "Port": 8080
      }
    }
  }
}
```

## Browser Config

```javascript
{
  "Modules": {
    "Root": {
      "Module": "xGraph:Widgets/RootView",
      "Par": {
        "Layout": "$CustomView"
      }
    },
    "CustomView": {
      "Module": "MyRepo:Path/To/CustomView"
    }
  }
}
```