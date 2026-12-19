# Offline Flatpak build

Install prerequisites once while online:

```sh
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user flathub org.flatpak.Builder
flatpak run org.flatpak.Builder --user --install-deps-from=flathub --install-deps-only build-naga com.nagapreview.NagaPreview.yml
```

Then build offline from the repository root:

```sh
flatpak run org.flatpak.Builder --user --force-clean --disable-rofiles-fuse --disable-download --disable-updates --install build-naga com.nagapreview.NagaPreview.yml
flatpak run com.nagapreview.NagaPreview
```

The local checkout is the application source. NuGet sources are cleared and publish uses --no-restore. The SDK supplies framework references and its official install.sh bundles the .NET runtime; no prebuilt Naga executable is used. The application retains network access at runtime for online features. GTK and X11 dependencies and actual offline build success still require testing.

Reference: https://docs.flatpak.org/en/latest/flatpak-builder-command-reference.html
