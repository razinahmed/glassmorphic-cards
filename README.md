# Glassmorphic Cards

![CSS](https://img.shields.io/badge/CSS-Glassmorphism-blue)
![HTML](https://img.shields.io/badge/HTML5-Components-orange)
![License](https://img.shields.io/badge/License-MIT-green)

A library of glassmorphism-style card components for modern web interfaces. Features frosted glass effects, backdrop blur, and translucent surfaces with customizable colors and border treatments.

## Features

- Multiple card variants (standard, elevated, bordered, floating)
- CSS backdrop-filter-based frosted glass effects
- Customizable transparency, blur radius, and border opacity
- Dark theme optimized with vibrant accent colors
- Responsive sizing and layout support
- Pure CSS implementation with no JavaScript required

## Tech Stack

| Technology | Purpose                 |
|------------|-------------------------|
| CSS3       | Glassmorphism effects   |
| HTML5      | Card markup             |
| Make       | Build automation        |

## Quick Start

1. Clone the repository:

```bash
git clone https://github.com/razinahmed/glassmorphic-cards.git
cd glassmorphic-cards
```

2. Include the stylesheet:

```html
<link rel="stylesheet" href="styles/theme.css" />
```

3. Create a glassmorphic card:

```html
<div class="glass-card">
  <h3>Card Title</h3>
  <p>Content with a frosted glass background effect.</p>
</div>
```

## Customization

```css
.glass-card {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 16px;
}
```

## Theme Variables

| Variable       | Value     | Description       |
|----------------|-----------|-------------------|
| `--primary`    | `#00d4aa` | Accent color      |
| `--background` | `#1e1e2e` | Base background   |

## Build

```bash
make build
make test
```

## Project Structure

```
glassmorphic-cards/
  styles/
    theme.css       # Glass effect styles
  Makefile          # Build commands
  LICENSE           # MIT License
```

## Contributing

Contributions are welcome. Please test glassmorphism effects across browsers, as backdrop-filter support varies.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
