# Design Brief

## Direction

Cinematic Confession — premium, emotionally expressive single-page experience that feels like high-end product design meets intimate storytelling.

## Tone

Refined minimalism with ambient depth — glassmorphism executed with restraint, intimate and moody, never flashy or cluttered.

## Differentiation

Animated floating blur orbs layered behind glassmorphic cards + smooth progressive text reveals (typewriter effect) + interactive choice buttons with warm glow = unforgettable emotional journey.

## Color Palette

| Token      | OKLCH       | Role                                    |
| ---------- | ----------- | --------------------------------------- |
| background | 0.08 0 0    | Deep navy, primary surface              |
| foreground | 0.96 0 0    | Off-white text, high contrast           |
| card       | 0.12 0 0    | Slightly elevated glass cards           |
| primary    | 0.75 0.22 280 | Purple accent (secondary depth)        |
| accent     | 0.58 0.24 315  | Vibrant pink (glow, highlights, CTAs) |
| muted      | 0.22 0 0    | Subtle borders, secondary text          |

## Typography

- Display: Space Grotesk — hero text, confession lines, dramatic moments (warm geometric warmth)
- Body: DM Sans — supporting copy, labels, subtle text (clean, highly readable)
- Scale: hero `text-5xl md:text-7xl`, h2 `text-2xl md:text-3xl`, body `text-base leading-relaxed`

## Elevation & Depth

Layered surface hierarchy via glassmorphism: animated blur orbs (background depth), glass cards with soft backdrop blur, micro-shadows on interactive elements; pink accent glow only on CTAs.

## Structural Zones

| Zone      | Background          | Border              | Notes                               |
| --------- | ------------------- | ------------------- | ----------------------------------- |
| Full Page | Animated gradient   | —                   | Dark blue to purple loop, 5–8s      |
| Hero Card | Glass + blur orbs   | white/10% border    | Centered, full viewport, z-1        |
| Content   | Alternating glass   | white/15% border    | Progressive reveal, fade-in slides  |
| Buttons   | Glass accent layer  | white/20% border    | Pink glow on hover                  |

## Spacing & Rhythm

Full-viewport sections with 60px–80px padding; 32px gaps between glass cards; 16px micro-spacing inside cards. Breathing room prioritized for emotional pacing.

## Component Patterns

- Buttons: Soft rounded (1rem), glass background, pink accent border on hover, scale 1.05 + glow shadow
- Cards: Rounded 1rem, backdrop blur 12–20px, bg-white/8–12%, border white/10–20%, shadow-glass
- Text: Progressive fade-in (0.6s) on load; typewriter effect (40–60ms per char) on hero lines

## Motion

- Entrance: Fade-in (0.6s ease-out) + slide-up (20px) on section visibility
- Hover: Scale 1.05 + pink glow shadow (0.2s) on buttons and interactive cards
- Decorative: Floating blur orbs (6–8s float loop, staggered 1s delay); continuous gentle movement

## Constraints

- No harsh animations; all motion cubic-bezier(0.4, 0, 0.2, 1) or ease-out
- Glass cards never fully opaque; maximum 12% white overlay
- Pink accent (#ec4899) reserved for CTAs and interactive states only, not section backgrounds
- Typography: Space Grotesk for hero/confession, DM Sans for everything else

## Signature Detail

Animated floating blur orbs as layered depth anchors; they sit behind all content and create cinematic atmosphere without competing for attention.

