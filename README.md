# Pallet-Designer-Tool

A browser-based tool for designing custom wood pallets with real-time visualization, material estimates, and cost breakdown.

---

## 📌 Project Overview

This tool allows users to:

* Input pallet dimensions, wood species, and layout specs
* Instantly view top and bottom deck boards and stringer placement
* Calculate board footage, weight, and estimated load capacity
* Estimate total build cost (lumber, nails, labor, treatment, branding)
* Export a downloadable cut sheet summary

Built entirely in **HTML/CSS/JavaScript** with no dependencies or backend, making it lightweight and portable.

---

## ✅ Features

* Custom input for deck board size, stringer count, species
* Load capacity estimate based on species strength
* Real-time pallet visualization
* Dual-deck support (top + bottom boards)
* Auto-calculated material usage and total weight
* Cost breakdown: lumber, nails, labor, treatment, branding
* Downloadable text summary for printing or records

---

## 🛠️ Tech Stack

| Layer         | Technology                        |
| ------------- | --------------------------------- |
| Frontend      | HTML, CSS, Vanilla JS             |
| Visualization | HTML/CSS + Absolute Positioning   |
| Output        | DOM Manipulation, Blob download   |
| Hosting       | Local browser, GitHub Pages ready |

---

## 📂 File Structure

```
pallet-designer/
├── index.html      # Main UI and logic
├── style.css       # Optional: separate CSS file
├── README.md       # Documentation (this file)
```

---

## 📸 Screenshots

*Add screenshots here to show the UI, results display, and pallet visualization.*

---

## 💡 Design Considerations

* Kept stack simple for offline/local use
* Visual layout uses scaled block widths with absolute positioning
* Stringers placed evenly beneath deck boards
* Costs auto-calculated from real-world formulas

---

## 📏 Formulas Used

* **Board Foot** = (Length x Width x Thickness) / 144
* **Weight** = Board Feet × Species Weight Factor
* **Load Capacity** = Base × Species Strength Multiplier
* **Total Cost** = Lumber + Nails + Labor + Treatment + Branding

---

## 🧪 Sample Inputs

| Field       | Value           |
| ----------- | --------------- |
| Length      | 48 in           |
| Width       | 40 in           |
| Deck Boards | 7 top, 5 bottom |
| Stringers   | 3               |
| Species     | Oak             |
| Board Width | 3.5 in          |
| Thickness   | 0.75 in         |

---

## 🔮 Future Enhancements

* Export to PDF
* Unit toggles (in/mm, lbs/kg)
* Save/load multiple designs
* Material optimization or AI recommendations
* CNC-ready export (e.g., DXF)

---

## 🧠 What I Learned

* DOM-based layout rendering with positioning math
* How to convert dimensional inputs into real-world estimates
* Project management for MVP feature prioritization
* Balancing usability, performance, and accuracy

---

## 📤 How to Use

1. Open `index.html` in your browser
2. Fill in your design specs
3. Click **Generate Pallet** to calculate
4. Click **Download Cut Sheet** to save a summary

---

## 📬 License

MIT — free to use, modify, and extend
