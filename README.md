# Tour Company Website (Demo)

A demo website for Saltmarsh Kayak Co., a fictional kayak tour company. Visitors can find a trip and see the price for their group without having to call or email.

**[View the live demo](https://andrewmanteza.github.io/Tour-Company-Website-Demo/)**

![Home page with an illustrated kayaker on a marsh at sunset](screenshot.png)

## Features

- **Trip filter:** show all trips, or only beginner or intermediate ones.
- **Live price calculator:** the total updates as you change the trip, adults or children. Children are half price, and groups go up to eight.
- **Quick choice:** "Choose" on a trip selects it in the booking form.
- **Enquiry form:** checks required fields and blocks past dates. It's a demo, so nothing is sent.
- **Responsive layout:** adapts from phone to desktop.
- **Illustrations drawn in SVG:** no photos to load.
- **Accessibility:** labelled form fields, visible keyboard focus and support for reduced motion.

## Built with

HTML, CSS and JavaScript, with no framework or build step. Fonts are Gabarito and Figtree from Google Fonts.

## Run it

Download `index.html` and open it in a browser. There's nothing to install.

## Change the trips and prices

Edit the `T` list in the script at the bottom of `index.html`:

| Key | Meaning |
|---|---|
| `n` | Trip name |
| `l` | Level (`Beginner` or `Intermediate`) |
| `h` | Length |
| `p` | Price per adult in dollars |
| `d` | Description |
| `c` | Three colors for the card illustration |
| `s` | Extra SVG shape for the card illustration |

## Use it for a real business

The form needs a form service or a small server to deliver enquiries. Replace the sample trips, prices and business name as well.
