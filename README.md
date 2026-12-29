<p align="center"><img src=".github/header.svg" alt="blood-winpdf: PDF pages as pictures, drawn by Windows" width="100%"></p>

# blood-winpdf

[![CI](https://github.com/msalexms/blood-winpdf/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-winpdf/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-winpdf?color=d3202f)](https://github.com/msalexms/blood-winpdf/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**The pages of a PDF as pictures, for Blood programs, drawn by the engine that Windows already has.**

Windows 10 and 11 bring a PDF engine, `Windows.Data.Pdf`, the one that Edge used to show documents. This library calls it from Blood without any C, and without stopping the program: the work goes on in the background, and you ask what is ready between one frame and the next.

## Features

- Draws any page at any width, as 8-bit RGBA.
- Nothing waits: opening and drawing are started, and `poll` says when they end.
- Asking for another page leaves the one that was being drawn, so scrolling fast doesn't pile up work.
- Documents with a password.
- Nothing to install or to ship: the engine is part of Windows.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.1`](https://github.com/msalexms/blood-winpdf/tree/v0.1.1); with Blood 0.0.19, [`v0.1.0`](https://github.com/msalexms/blood-winpdf/tree/v0.1.0). Blood is pre-alpha, so expect this library to change with it.

The engine is made of COM objects, whose methods are called through pointers. Blood only lets the packages of your own workspace do that, so it refuses this one as a `.Git` dependency, in all its versions: have a copy of it beside your program.

```sh
git clone --branch v0.1.2 https://github.com/msalexms/blood-winpdf winpdf
```

A `workspace.blood` in the folder where both are says so, here with the program in `app`:

```blood
Workspace { members: ["app", "winpdf"] }
```

And in the `package.blood` of the program:

```blood
deps: [
    Dep { name: "winpdf", allow_ffi: true }
]
ffi: Ffi {}
```

`main` has to provide `winpdf.WinPdfSys` inside of `std.Unsafe`:

```blood
provide { std.Unsafe } {
    provide { winpdf.WinPdfSys } { run() }
}
```

## Quick start

```blood
/// To call once in each frame: draws the first page when the document is ready, and gives it.
fn first_page(mut doc: winpdf.Document) -> Option<winpdf.Drawn> needs { winpdf.WinPdfSys } {
    match doc.poll()? {
        .Opened => {
            if doc.state is .Ready { let _ = doc.draw(0, 1200) }
            .None
        }
        .Drawn { .. } => doc.take()
        .Missed { .. } => .None
    }
}
```

`winpdf.open(bytes, "")` gives the `Document`.

## Guide

### Opening

`open` copies the bytes and comes back at once. When `poll` gives `Opened`, `state` is `Ready`, and `pages` has the size of each page in points of 1/96 of an inch, or it is `Failed` and says why. A document of thousands of pages is measured little by little.

### Drawing

`draw(page, width)` starts one page. There is one at a time: starting another leaves the first. For a screen with a scale, multiply the width by it, and the text will be sharp.

### Closing

`close` lets go of the objects of Windows. Call it when the document is no longer shown.

### Threads

Call everything from the same thread. If it has no COM apartment yet, `open` and `is_available` make it a multithreaded one; one that your toolkit prepared is good too, as long as it handles its messages.

## API

| API | What it does |
| --- | --- |
| `is_available()` | Whether this system has the engine |
| `open(data, password)` | Starts to read a document |
| `Document.poll()` | What happened: `Opened`, `Drawn { page }`, `Missed { page, why }` or nothing |
| `Document.is_busy()` | Whether to call `poll` again soon |
| `Document.draw(page, width)`, `Document.stop()` | Starts a page, or leaves it |
| `Document.take()` | The page that was drawn: `page`, `w`, `h` and `pixels` |
| `Document.close()` | Lets go of everything |
| `Document.state`, `Document.pages` | `Loading`, `Ready` or `Failed { why }`, and the size of the pages |
| `Problem` | `NoEngine`, `Damaged`, `Password` or `System { code }` |

## Platforms

Windows 10 and 11. Elsewhere it compiles, and every document fails with `NoEngine`. The tests that draw run on Windows; CI checks the rest on Linux.

## Limits

- It gives pictures: there is no text to select or to search, no links and no forms.
- A document stays in memory while it is open.

## Development

```sh
blood test
```

## Related

- [blood-tiff](https://github.com/msalexms/blood-tiff): TIFF pictures, that also come from scanners.

## Licence

MIT, see [LICENSE](LICENSE).
