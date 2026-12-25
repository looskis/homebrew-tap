<h1>
  <a name="looskis-homebrew-tap"></a>
  <picture>
    <source media="(max-width: 640px)" srcset="docs/brand/homebrew-tap-compact.jpg">
    <img src="docs/brand/homebrew-tap.jpg" width="100%" alt="Homebrew tap — Install Looski tools on your Mac.">
  </picture>
</h1>

Install a formula from the shared tap:

```sh
brew install looskis/tap/blueski
blueski setup
brew services start blueski

brew install looskis/tap/taski
taski setup
brew services start taski

brew install looskis/tap/pingski
brew services start pingski
```

Formula sources live in the individual project repositories and are copied
here when a release is published.
