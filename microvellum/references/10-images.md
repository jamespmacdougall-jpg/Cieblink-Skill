# Images in Report Designer

Source: https://community.microvellum.com/portal/en/kb/articles/loading-images-in-report-designer

---

## Supported Image Formats

The Image component supports: **WMF, EMF, ICO, PNG, GIF, TIFF, JPEG, BMP**

---

## Adding an Image Component

1. Place an **Image** component on the band or page
2. Double-click the component to open the **Image Editor**
3. Choose the loading method (see below)

---

## Methods to Load an Image

### 1. From a File
Use the **File** property — specify the full file path to the image.

When the report renders, the engine checks if the file exists and loads it.

Example path: `C:\CompanyLogo\logo.png`

### 2. From an Expression
Use the **Expression tab** of the Image Editor. Supports conditional image loading.

Example expression:
```
{Image.FromFile("C:\Images\logo.png")}
```

Expressions allow you to apply conditions — e.g., load a different image depending on a data value.

### 3. From a Data Column
Use the **Data Column property** — select a column from the data source that contains image data
(stored as binary/blob in the database).

Useful for part diagrams or product images stored in the Microvellum database.

### 4. From a Hyperlink
Use the **Hyperlink tab** — enter a URL to an image hosted online.

---

## Image Display Properties

### Stretch Property
Controls how the image fits within the Image component's boundaries:

| Value | Behavior |
|---|---|
| None | Image displays at original size, may be clipped |
| Stretch | Image stretches to fill the component, may distort |
| AutoSize | Component resizes to match image dimensions |
| ZoomIn | Image scales up to fill component, maintains aspect ratio |
| ZoomOut | Image scales down to fit component, maintains aspect ratio |
| Zoom | Scales both up and down to fit, maintains aspect ratio |

See: https://community.microvellum.com/portal/en/kb/articles/image-component-stretch-property-in-report-designer

### Horizontal Alignment
Accessed through the **Style Designer → Object Inspector → Appearance → Horizontal Alignment**
Options: Left, Center, Right

### Vertical Alignment
Accessed through the **Style Designer → Object Inspector → Appearance → Vertical Alignment**
Options: Top, Center, Bottom

---

## Practical Tips

- For company logos: use "From a File" with a consistent path across all machines
- For part/product images from the database: use "From a Data Column"
- For conditional images (e.g., show a checkmark if a condition is met): use an Expression
- Use **Zoom** or **ZoomOut** stretch modes to maintain aspect ratio for logos and diagrams
