## .withFont

Use .withFont to easily add font-related modifiers to any View.

```
Text("Hello, world.")
     .withFont(font: .headline, color: .red)
```

Optionally customize the lineLimit 

```
Text("Hello, world.")
     .withFont(font: .headline, color: .red, lineLimit: 3, minimumScaleFactor: 0.7)
```

