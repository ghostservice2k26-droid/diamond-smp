# Diamond SMP Font Pack

Small Java resource pack that replaces the Minecraft default font with a bold DejaVu Serif bitmap font. The font has a visibly different serif style and includes basic Greek glyphs.

## Install

1. Upload `Diamond-SMP-Resource-Pack.zip` somewhere reachable by HTTPS.
2. Set this in `server.properties`:

```properties
resource-pack=https://your-domain.example/Diamond-SMP-Resource-Pack.zip
resource-pack-sha1=<SHA1_OF_ZIP>
resource-pack-prompt=Diamond SMP custom font
resource-pack-required=true
```

3. Restart or reload server properties and ask clients to accept the resource pack.

The generated pack changes text consistently across the game UI and nametag text. It does not include Minecraft assets; it contains a generated bitmap font, metadata, and the DejaVu font license notice.
