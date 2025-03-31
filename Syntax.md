# Discord Embed Elements & Syntax (Python)
### Embed Element Details
- **`title`**  
  - **Syntax**: `title="Text"` (in constructor)  
  - **Purpose**: Bolded title at the top (max 256 characters).
- **`description`**  
  - **Syntax**: `description="Text"` (in constructor)  
  - **Purpose**: Main body text below title (max 4096 characters).
- **`color`**  
  - **Syntax**: `color=discord.Color.<color>()` or `color=0xRRGGBB`  
  - **Purpose**: Colored bar on the left side (e.g., `discord.Color.green()`).
- **`url`**  
  - **Syntax**: `url="https://..."` (in constructor)  
  - **Purpose**: Makes the title a clickable link.
- **`thumbnail`**  
  - **Syntax**: `embed.set_thumbnail(url="https://...")`  
  - **Purpose**: Small image in the top-right corner (e.g., server icon).
- **`image`**  
  - **Syntax**: `embed.set_image(url="https://...")`  
  - **Purpose**: Large image displayed below description/fields.
- **`author`**  
  - **Syntax**: `embed.set_author(name="Text", url="https://...", icon_url="https://...")`  
  - **Purpose**: Displays a name (and optional icon/link) at the top.
- **`footer`**  
  - **Syntax**: `embed.set_footer(text="Text", icon_url="https://...")`  
  - **Purpose**: Small text (and optional icon) at the bottom.
- **`fields`**  
  - **Syntax**: `embed.add_field(name="Text", value="Text", inline=Bool)`  
  - **Purpose**: Key-value pairs (up to 25); `inline=True` puts them side-by-side.
- **`timestamp`**  
  - **Syntax**: `embed.timestamp = datetime_object`  
  - **Purpose**: Adds a timestamp to the footer, formatted by Discord (e.g., "Today at 12:00 PM").
#### Limits
- **Total Characters**: 6000 across all elements.  
- **Fields**: Max 25.  
- **URLs**: Must be valid image links (e.g., `.png`, `.jpg`) for `thumbnail`, `image`, `icon_url`.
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