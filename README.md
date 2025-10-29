# Tarkov Stash UI

Escape from Tarkov style inventory management system

![Tarkov Stash UI](https://img.shields.io/badge/version-1.0.0-blue)

## 🎮 Features

- **Grid-based Inventory** - 10x20 cell stash system
- **Drag & Drop** - Freely place and move items
- **Real-time Preview** - Visual feedback for valid/invalid placement
- **Item Management**
  - Various item sizes (1x1 to 5x5)
  - Quantity display (ammo, stackable items)
  - Durability display (weapons, gear)
- **Search Functionality** - Search by item name or type
- **Filter System** - Filter by weapon, gear, ammo, medical, etc.
- **Auto Sort** - Automatically organize items efficiently
- **Statistics Display** - Real-time capacity, item count, and total value

## 🚀 Demo

Live demo on GitHub Pages: [Demo](https://yourusername.github.io/tarkov-stash-ui/)

## 📦 Usage

### Run Locally

1. Clone this repository
```bash
git clone https://github.com/yourusername/tarkov-stash-ui.git
cd tarkov-stash-ui
```

2. Open `index.html` in your browser
```bash
open index.html
# or
python -m http.server 8000
# Access http://localhost:8000
```

### Controls

#### Place Items
- Drag items from the sidebar item pool
- Drop on any grid location

#### Move Items
- Drag items in the stash
- Drop to move to another location

#### Delete Items
- Right-click on items

#### Other Features
- **Search**: Use search box at the top to find items
- **Filter**: Use toolbar buttons to filter by category
- **Auto Sort**: Click ⚡ sort button to auto-organize items
- **Clear**: Click 🗑 clear button to remove all items

## 🛠️ Tech Stack

- **HTML5**
- **CSS3**
  - CSS Grid
  - Flexbox
  - Custom Properties
- **Vanilla JavaScript**
  - Drag and Drop API
  - Event Listeners
  - Dynamic DOM Manipulation

## 📝 File Structure

```
tarkov-stash-ui/
├── index.html          # Main file (HTML/CSS/JS combined)
├── README.md           # This file
└── screenshots/        # Screenshots (optional)
```

## 🎨 Customization

### Change Grid Size
```javascript
const GRID_WIDTH = 10;  // Number of horizontal cells
const GRID_HEIGHT = 20; // Number of vertical cells
```

### Add Custom Items
```javascript
itemTemplates.push({
    id: 'custom_item',
    name: 'Custom Item',
    icon: '🎯',
    width: 2,
    height: 2,
    type: 'gear',
    value: 50000,
    stackable: false
});
```

### Change Colors
Easily customizable via CSS variables:
- Background: `#0d0d0d`
- Accent: `#c9b998`
- Cell Background: `#141414`

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

MIT License

## 🙏 Acknowledgments

- Inspired by the amazing UI/UX design of Escape from Tarkov
- [Battlestate Games](https://www.escapefromtarkov.com/)

## 📸 Screenshots

![Main Screen](screenshots/main.png)
![Item Placement](screenshots/drag-drop.png)

---

Made with ❤️ by [Your Name]
