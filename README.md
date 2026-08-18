# Taper Check v2

Mobile-first React + Vite taper quantity calculator.

## Modes
1. Dose-based taper: target dose + tablet strength -> tablets/dose.
2. Tablet-count taper: tablets/dose + tablet strength -> target dose.

## Formula
Target dose mode:
`target dose / tablet strength = tablets per dose`

Quantity:
`tablets per dose * doses per day * duration in days`

Duration:
- 1 day = 1 day
- 1 week = 7 days
- 1 month = 30 days

## Checks
The app validates inputs, flags uneven dose-to-tablet conversions, and warns about increases in target dose, tablets/dose, or frequency between consecutive stages.

## Local verification
`npm install`
`npm test`
`npm run build`

## Vercel
Framework: Vite
Build: `npm run build`
Output: `dist`
Install: `npm install`
No environment variables are required.

The tool is a calculation/checking aid and does not determine clinical appropriateness.
