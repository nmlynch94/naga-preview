# Experimental Flatpak

Build from this checkout in Desktop Mode:

```sh
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user flathub org.flatpak.Builder
flatpak run org.flatpak.Builder --user --force-clean --disable-rofiles-fuse --install-deps-from=flathub --install build-naga com.nagapreview.NagaPreview.yml
flatpak run com.nagapreview.NagaPreview
```

The manifest compiles local source and bundles .NET. No Wine or EVE installation is included. EVE Flatpak prefix access is read-only. Select the EVE logs directory manually in Performance if detection fails. SDK extension availability, GTK dependencies, X11 capture and Game Mode are unverified.
