# Design Notes

Internal reference for the visual and structural decisions in this profile README.
Not intended as public documentation.

---

## Typography

| Role        | Font Stack                                                                                          |
|-------------|-----------------------------------------------------------------------------------------------------|
| All         | `-apple-system, BlinkMacSystemFont, 'SF Pro Display', 'SF Pro Text', 'Helvetica Neue', Helvetica, Arial, sans-serif` |

| Role        | Size   | Weight | Tracking   | Color      |
|-------------|--------|--------|------------|------------|
| Heading     | 40px   | 600    | -0.02em    | `#1d1d1f`  |
| Body Large  | 21px   | 400    |  0.005em   | `#86868b`  |
| Body        | 17px   | 400    | -0.01em    | `#1d1d1f`  |
| Caption     | 15px   | 400    |  0.005em   | `#86868b`  |
| Micro       | 13px   | 400    |  0.005em   | `#86868b`  |

**Note:** GitHub sanitizes inline `style` attributes, so these values are the *design intent*.
The rendered README uses semantic tags (`<h2>`, `<sub>`, `<b>`) that GitHub maps to its own type scale.
Match the intent, not the exact pixels.

---

## Color Palette (Apple System Colors)

```css
--label-primary:        #1d1d1f
--label-secondary:      #86868b
--label-tertiary:       #a1a1a6
--background-primary:   #ffffff
--background-secondary: #f5f5f7
--background-tertiary:  #e5e5e7
--accent:               #0071e3
--accent-hover:         #0077ed
--separator:            #e5e5e7
