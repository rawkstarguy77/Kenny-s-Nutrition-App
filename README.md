# Kenny-s-Nutrition-App
Nutrition app
# My Nutrition Tracker — iPhone starter app

## Included in this first version
- Picture/emoji category home screen: Greens, Meats, Proteins, Drinks, Condiments, Fruits, Units, Vegetables
- Browse foods by category and search within a category
- Add, edit, and delete custom foods
- Nutrition fields per serving: calories, protein, carbs, fat, fiber, sodium
- Add servings to a daily diary and calculate daily totals
- Editable calorie and macro goals
- JSON export/import backup
- Local browser storage; no account or subscription

## Important limitations
- Food nutrition values in the starter library are approximate examples. Confirm values against the food label or a trusted database.
- Barcode scanning and automatic online nutrition lookup are not connected in this starter build.
- Data is stored locally in the browser on the device. It does not automatically sync to iCloud or other devices. Export a backup regularly.
- This is a PWA source package, not a signed native iOS IPA. It must be hosted on HTTPS before adding it to the iPhone Home Screen.

## Deploy free (GitHub Pages)
1. Create a GitHub account/repository and upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
2. In repository Settings → Pages, publish from the main branch/root.
3. Open the HTTPS Pages URL in Safari on your iPhone.
4. Tap Share → Add to Home Screen → Add.

You can also host these three files on any HTTPS static web host.
