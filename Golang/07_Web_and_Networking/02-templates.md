# 7.2 — Templates

> Go has two template packages in the standard library: `text/template` and `html/template`. The syntax is identical; only `html/template` does **context-aware escaping** to defend against XSS. For HTML output, use `html/template`. Always.

## Why templates at all

In an SPA-heavy world, server templates feel old. They're not — they still beat SPAs for:

- **Server-rendered marketing pages**, dashboards, admin UIs.
- **Email templates** (HTML email is sandboxed; no JS).
- **Anything SEO-sensitive** where you want HTML in the first byte.

Go templates are fast (compiled once, reused), safe against XSS, and need zero dependencies.

## The two-package split

| Package | Use for |
|---|---|
| `text/template` | Plain text — emails (text part), config files, code generation |
| `html/template` | HTML output — auto-escapes by context (HTML body, attribute, JS, URL, CSS) |

```go
import "html/template"   // for HTML
import "text/template"   // for everything else
```

Same syntax. Don't import both with the same alias.

## Basic execution

```go
t, err := template.New("hello").Parse("Hello {{.Name}}!\n")
if err != nil { log.Fatal(err) }

t.Execute(os.Stdout, struct{ Name string }{"World"})
// Hello World!
```

`{{ ... }}` are **actions**. `.` is the current data — initially the value passed to `Execute`. `{{.Name}}` looks up the `Name` field (must be exported).

For HTML, swap the import:

```go
import "html/template"

t, _ := template.New("page").Parse(`<h1>Hi {{.Name}}</h1>`)
t.Execute(w, data)
```

If `data.Name` is `<script>alert(1)</script>`, `html/template` writes `&lt;script&gt;...`. `text/template` writes the raw string — XSS shipped.

## Syntax basics

### Actions

```
{{.Field}}           ── field access
{{.Method}}          ── method call (no args)
{{.Method "x"}}      ── method call (with args)
{{index .M "key"}}   ── map lookup
{{$x}}               ── variable
```

### Pipelines

Like shell pipes — output of one becomes input of next:

```
{{.Name | upper | printf "%q"}}
```

Reads left-to-right. Common helpers: `printf`, `len`, `not`, `eq`, `lt`, plus any custom funcs you register.

### Control flow

```
{{if .LoggedIn}}
  Welcome, {{.User}}!
{{else}}
  <a href="/login">Sign in</a>
{{end}}

{{range .Items}}
  <li>{{.Name}} — ${{.Price}}</li>
{{else}}
  <li>No items.</li>
{{end}}

{{with .User}}
  {{.Name}} {{.Email}}        {{/* . is now .User inside this block */}}
{{end}}
```

`range` iterates over slices, arrays, maps, channels. Inside, `.` is the current element. `{{else}}` on a range fires when the collection is empty.

### Variables

```
{{$i := 0}}
{{range $idx, $item := .Items}}
  {{$idx}}: {{$item.Name}}
{{end}}
```

Variables start with `$`. Assigned once with `:=`, reassigned with `=`.

## Composition — partials and inheritance

Templates compose via `{{define}}` and `{{template}}`:

```go
const layout = `
{{define "layout"}}
<!doctype html>
<html><head><title>{{.Title}}</title></head>
<body>
  {{template "content" .}}
</body></html>
{{end}}

{{define "content"}}
  <h1>default content</h1>
{{end}}
`

const page = `
{{define "content"}}
  <h1>{{.Heading}}</h1>
  <p>{{.Body}}</p>
{{end}}
`

t := template.Must(template.New("").Parse(layout))
t = template.Must(t.Parse(page))   // page's "content" overrides layout's
t.ExecuteTemplate(w, "layout", data)
```

Later `Parse` calls **override** templates with the same name. That's how you do layout inheritance: parse the layout first, then page templates redefine `content`.

For files: `template.ParseFiles("layout.html", "page.html")` or `template.ParseGlob("templates/*.html")`. Modern Go embeds via `//go:embed`:

```go
//go:embed templates/*.html
var tmplFS embed.FS

var tmpl = template.Must(template.ParseFS(tmplFS, "templates/*.html"))
```

## Custom functions

Register via `Funcs` **before** parsing:

```go
funcs := template.FuncMap{
    "upper":     strings.ToUpper,
    "fmtTime":   func(t time.Time) string { return t.Format("2006-01-02") },
    "asset":     func(p string) string { return "/static/" + p },
}

t := template.Must(template.New("page").Funcs(funcs).ParseFiles("page.html"))
```

Then `{{fmtTime .CreatedAt}}` works in the template.

## Context-aware escaping

This is `html/template`'s killer feature. It tracks where in the HTML grammar your data is interpolated and escapes accordingly:

```html
<a href="/u/{{.Name}}">          {{/* URL-escapes */}}
<div data-x="{{.Name}}">         {{/* attribute-escapes */}}
<script>var n = {{.Name}};</script>  {{/* JS-escapes (quotes string!) */}}
<style>color: {{.Color}};</style>   {{/* CSS-escapes */}}
<p>{{.Body}}</p>                 {{/* HTML-body-escapes */}}
```

Each context gets a different escaper. You can't break out unless you opt out explicitly with `template.HTML(s)`, `template.JS(s)`, `template.URL(s)` — these "I trust this" wrapper types disable escaping. **Never apply them to user input.**

## Real-world patterns

### HTTP handler

```go
var pageTmpl = template.Must(template.ParseFiles("page.html"))

func handler(w http.ResponseWriter, r *http.Request) {
    data := PageData{Title: "Home", User: getUser(r)}
    if err := pageTmpl.Execute(w, data); err != nil {
        // already wrote partial body — log only
        slog.Error("template", "err", err)
    }
}
```

In dev, reparse on every request for fast iteration. In prod, parse once at startup (`template.Must` panics on parse errors — that's what you want at startup).

### Email templates

```go
text := template.Must(template.New("body").Parse("Hi {{.Name}}, your order #{{.ID}} shipped."))
html := htmltemplate.Must(htmltemplate.New("body").Parse(`<p>Hi {{.Name}}, ...</p>`))

var textBuf, htmlBuf bytes.Buffer
text.Execute(&textBuf, data)
html.Execute(&htmlBuf, data)

// send multipart MIME with both parts
```

## When NOT to use templates

- **Single-page apps** — render on the client via React/Vue/Svelte; serve JSON from Go.
- **Static sites** — use Hugo, Eleventy, or a generator. Don't reimplement.
- **Heavy JS interactivity** — templates are static once shipped. Use [HTMX](https://htmx.org) if you want server-rendered with sprinkles of interactivity (works beautifully with Go templates).

## Modern third-party: templ

[templ](https://templ.guide) is a Go-native, type-safe templating language that compiles to Go. Worth a look if you write a lot of templates — IDE autocomplete, refactoring, and component composition that feels like JSX.

```go
templ Greeting(name string) {
    <h1>Hello { name }</h1>
}
```

`html/template` is the safe default. `templ` is the modern upgrade.

## Summary

| Concern | Default |
|---|---|
| HTML output | `html/template` (never `text/template`) |
| Non-HTML | `text/template` |
| Embedding | `//go:embed` + `ParseFS` |
| Layouts | `{{define}}` + `{{template}}` + multiple `Parse` |
| Trusted HTML | `template.HTML(s)` — sparingly, never with user data |
| Type safety | Consider [templ](https://templ.guide) |

Next: RPC and gRPC for service-to-service communication.
