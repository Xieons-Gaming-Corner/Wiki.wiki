# Discord Embed Formatting & Syntax with Python

```python
embed = discord.Embed(
    title="Embed Title",           # Main title (256 char limit)
    description="Embed Description",  # Main body text (4096 char limit)
    color=discord.Color.blue(),    # Side color bar (discord.Color or int)
    url="https://example.com"      # Makes title a clickable hyperlink
)

# Thumbnail (small image, top-right corner)
embed.set_thumbnail(url="https://example.com/thumbnail.png")

# Image (large image, below description)
embed.set_image(url="https://example.com/image.png")

# Author (name/icon at top)
embed.set_author(
    name="Author Name",
    url="https://example.com",         # Optional clickable link
    icon_url="https://example.com/icon.png"  # Optional small icon
)

# Footer (text/icon at bottom)
embed.set_footer(
    text="Footer Text",
    icon_url="https://example.com/footer_icon.png"  # Optional small icon
)

# Fields (up to 25, name-value pairs)
embed.add_field(
    name="Field Name",    # 256 char limit
    value="Field Value",  # 1024 char limit
    inline=True           # True = side-by-side, False = stacked
)

# Timestamp (displays in footer, formatted by Discord)
embed.timestamp = datetime.utcnow()  # Takes a datetime object```