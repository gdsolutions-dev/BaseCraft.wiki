A theme is a set of colors and fonts that gives your forms and reports one consistent look. BaseCraft ships six themes and lets you make your own.

The built-in themes are BaseCraft, Ardoise, Forêt, Sable, Océan and Prune.

A theme has two halves, each with its own name:

- a **color scheme**: 12 colors (Background 1 and 2, Text 1 and 2, Accent 1 to 6, Hyperlink, Followed Hyperlink), each in a **light** and a **dark** version;
- a **font scheme**: a **Headings** font and a **Body** font, always chosen among the fonts BaseCraft embeds, so a PDF looks the same on every computer.

## Open the theme galleries

1. Open a form or a report in Design view or Layout view.
2. In the **Themes** group of the **Form Design** or **Report Design** tab, click **Themes**, **Colors** or **Fonts**.

Each button opens a gallery with three sections: *In this database* (what the object uses now, marked), *Custom* (your own themes) and the built-in set. **Colors** changes only the colors and keeps the fonts. **Fonts** changes only the fonts and keeps the colors.

## Apply a theme

- **Left click** an item to apply it to **all matching objects**. It becomes the database default, and every form (or every report, depending on where you are) that had its own theme goes back to following it. Open forms or reports get the change as one edit you can undo with Ctrl+Z, and are saved with your next Ctrl+S.
- **Right click** an item to list all the actions:
  - *Apply to All Matching Objects* (same as left click).
  - *Apply to This Object Only*: the object keeps its own theme, saved with it. One undo step.
  - *Set as Default for This Database*: changes the default only. Objects that have their own theme keep it.

> **Note:** Forms and reports are separate. Applying a theme from a form never changes your reports, and the other way round. Nothing is disabled because of unsaved changes. In a database opened read-only the galleries still open so you can look, but nothing can be applied.

## Customize colors or fonts

1. At the bottom of the **Colors** or **Fonts** gallery, click **Customize Colors...** or **Customize Fonts...**.
2. Edit the copy in the dialog. In *Customize Colors*, each color has a Light and a Dark column. The Dark column follows the Light one until you edit it.
3. Click **OK** to apply the result to this object only, **Save** to store it as one of your themes, or **Cancel** to leave the object untouched.

## Save and delete your own themes

1. Apply or customize the theme you want to keep.
2. At the bottom of the Themes gallery, click **Save Current Theme...** and type a name. A name already used asks before replacing it. Built-in names are refused.
3. Your theme appears in the *Custom* section. To remove it, right click it and choose **Delete**.

Saving from *Customize Colors* or *Customize Fonts* adds a theme in the same way.

> **Note:** Your themes are kept with your Windows, macOS or Linux user account, not in the database. Applying one copies it into the database or the object, so a database opened on another computer keeps its look.

## Use theme colors and fonts on controls

In the Property Sheet and in the color picker, a color can be a theme color (for example *Accent 2, Lighter 80%*). It then follows the theme when you change it. A color typed as `#rrggbb` never changes.

For fonts, choose `(Headings)` or `(Body)`. New controls use `(Body)`.

## Dark mode

A form follows the application's light or dark mode and uses the matching version of the palette. In a dark palette, *Background 1* is a dark color and *Text 1* a light one: the names describe the role, not the lightness.

**Reports are always light.** The report preview, the PDF and printing always use the light palette, whatever mode the application is in.

See also: [Forms](Forms), [Reports](Reports), [Charts](Charts), [Layout View](Layout-View), [Options](Options)
