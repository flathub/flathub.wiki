<!-- Copyright [year] [name] -->

These aren’t necessarily _requirements_, those are covered in [[App-Requirements#Appstream]]. These are more tips/best practices to help you get your AppData up to spec.

Note: these guidelines are curated for Flatpak use-cases, they don’t cover anything else. Don’t forget to consult the [official documentation](https://www.freedesktop.org/software/appstream/docs/chap-Metadata.html) for more in-depth info.

### Making sure `appstream-util` is up-to-date

Depending on your distribution, it might be a good idea to use the `appstream-util` from the SDK instead, to get an updated one. You can do so easily with a simple:

```
$ flatpak run --filesystem=host --share=network org.freedesktop.Sdk//18.08
sh-4.4$ appstream-util --version
Version:	0.7.13
```

### Path and filename

Place the AppData file into `/app/share/metainfo/`, name it `%{id}.appdata.xml`, where `%{id}` is the [#ID](https://github.com/flathub/flathub/wiki/AppData-Guidelines#id).

The old path is `/app/share/appdata/`—you needn’t fix this, it’ll work, but bonus points if you do.

### Upgrading

If you already have an AppData file, it’s a good idea to run it through `appstream-util upgrade`, which does some automatic fixes.

Although for backwards compatibility with RHEL 7 it uses `<component type="desktop">`, whereas the correct (new) type is `"desktop-application"`.

### Header

All AppData files should start with:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Copyright [year] [name] -->
<component type="desktop-application">
```

Note: the copyright notice is only necessary to pass `validate-strict`, but it’s still a good idea.


### ID

The ID should be the same as the [[App-Requirements#Application-ID]]:

```xml
<!-- Good -->
<id>org.flatpak.qtdemo</id>

<!-- Bad -->
<id>org.flatpak.qtdemo.desktop</id>
<id>qtdemo.desktop</id>

<!-- Incorrect -->
<id>qtdemo</id>
```

Note: when omitting the `.desktop` part, you have to add a `type="desktop-id"` [#Launchable](#Launchable) in order for data to be pulled from the desktop file.

### Translations

In order for software centers to detect the available translations, you have to include a `<translation/>` tag. You also need to supply a name, which you can find out easily, e.g.:
 * for `gettext`:
   * from the prefix of the `.mo` files, e.g. `gnome-builder.mo`, you’ll find these under `/app/share/locale/**/`
   * from the `.po` files in the project source code
 * for `qt`:
   * from the prefix of the `.qm` files, e.g. `qtdemo.en_US.qm`, which you can usually find in `/app/share/<app-name>/**/`

But generally they match the repository/tarball name of the project.

You can specify this tag multiple times if needed.

```xml
<translation type="gettext">gnome-builder</translation>
<translation type="qt">qtdemo</translation>
```

### Launchable

Basically describes how to launch this software. If a desktop file is linked, `appstream-glib` will pull data from it, namely categories and icons.

```xml
<launchable type="desktop-id">mscore.desktop</launchable>
```

### Provides

We can use this to link to other instances using a different ID, whether the app was renamed, but especially if there are distributions using the old naming scheme out there. It also prevents ODRS reviews to be “lost” on a rename.

Note that the old desktop file name is automatically added if we use `rename-desktop-file` in the Flatpak manifest.

```xml
<provides>
  <id>qtdemo.desktop</id>
</provides>
```

### Icons and categories

They should be pulled from the desktop file, unless we want to override them (even though then it might be a better idea to patch the desktop file itself).

### OARS information

Use the [OARS website](https://hughsie.github.io/oars/generate.html) to generate these. The old generator also included all the `none`-value entries—it no longer does this, you can safely remove them. If it only consists of `none` values, it’s safe to shorten it to just:

```xml
<content_rating type="oars-1.1" />
```

### Kudos

Currently GNOME Software specific, they act as a kind of “awesomeness score” for you app. Many of them get added automatically by `appstream-glib`, you can check which in `/app/share/app-info/xmls/<app-id>.xml.gz`. If you feel like you’re [missing some](https://gitlab.gnome.org/GNOME/gnome-software/blob/master/doc/kudos.md) which your software deserves, you can add them manually:

```xml
<kudos>
  <kudo>ModernToolkit</kudo>
  <kudo>UserDocs</kudo>
</kudos>
```

Note: for some of these, e.g. the above-mentioned, adding them manually is the only way to get them. But beware:

> Although, please bear in mind any application that is found cheating, i.e. adding kudos artificially will have **all** the kudos manually removed with a blacklist rule in the AppStream builder.

### Content

For the quick guidelines for the actual content (descriptions, screeshots), see the Appstream [docs](https://www.freedesktop.org/software/appstream/docs/chap-Quickstart.html).