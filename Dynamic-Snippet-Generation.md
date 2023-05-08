ProbeJS v4.6.0 allows users to add user-defined snippets at runtime.

## Adding snippets with choices

Snippets added in this way will work like `@item` and other similar registry snippets. Snippets added in this way will always be prefixed with `@`.

To add the snippet, listen to the `ProbeJSEvents.generateDoc` in `server_scripts`, like:

```js
ProbeJSEvents.generateDoc(event => {
    event.addSnippet("metal", ["gold", "iron", "copper", "netherite"],  "A collection of metals")
})
```

The first argument will be the type and prefix of this snippet. This means it will pop up if `@metal` is typed in the example:

<p align="center" width="100%">
<img src="https://user-images.githubusercontent.com/24620047/236835791-8ec0932b-471b-42f4-9f65-5744de68dbcb.gif">
</p>