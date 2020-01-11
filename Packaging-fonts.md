Most Windows programs use fonts provided by the "Microsoft Core Fonts for the Web" package and would be relatively easy to package, just run:

```bash
./Wine-*-x86_64.AppImage winetricks "My Bottle" corefonts
```

But, we have a huge problem by doing it, Microsoft only allow the distribution of these packages in binary form. So we have two situations depending the kind of application:

### 1. The application processes text
> The exception is code editors

In that case, it's very simple, just **don't** package fonts, but why?


> Wine can handle fonts outside bottle so in these case the better aproach is tell user to install the "MS Core Fonts"

This case applies to any software that's treat text as graphics too, like image editors, slide software, Text processor, etc...

### 2. The application needs a specific font for UI proposites

In this situation you must package only the needed font for displaying content, for example, VisualG (a code editor) depends of "Courier New", to package only "Courier New" just replace "corefonts" with "courier":

```bash
./Wine-*-x86_64.AppImage winetricks "My Bottle" courier
```
The **Win32 AppImage** will replace the font fromMicrosoft Core with the nearest respecting free and open source font automagically. Currently the following fonts are supported:

| Microsoft Core Font |    | Free alternative |
|---------------------|----|------------------|
| Andale Mono         | => | DejaVu Sans Mono |
| Arial               | => | Liberation Sans  |
| Courier New         | => | Liberation Mono  |
| Times New Roman     | => | Liberation Serif |
