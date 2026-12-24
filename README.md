# Chargerchi: store redesign proposal

A static homepage redesign proposal for an electric vehicle charger store, in English and Persian.

**[Open the live preview](https://adelehshafi.github.io/chargerchi-redesign/)** · [Persian version](https://adelehshafi.github.io/chargerchi-redesign/?lang=fa)

> **Status:** Redesign proposal, not the official store. No backend is connected. The cart only counts items, and nothing can be ordered or paid for here.

![Home page with a 3D wall charger](docs/preview.jpg)

## What the page includes

- 3D wall charger in the hero, with a photo as the fallback when WebGL is not available
- Charger finder: choose the connector and the use, and get one matching product
- Product grid with category filters, live search, and a cart counter
- Charging time calculator based on battery size, charger power, and current charge
- Overnight charging story, category banners, and buying guides

## Built with

Plain HTML, CSS, and JavaScript in one file, with no build step. Three.js loads from a CDN, and the fonts load from Google Fonts.

## What is simulated

| In this preview | A production store would need |
| --- | --- |
| Products and prices are written into the page | A catalog and live stock |
| Dollar prices use a fixed sample exchange rate | A current rate, or prices set per currency |
| The cart is a counter | Cart, checkout, payment, and order handling on a server |
| Articles are titles only | A blog or content system |
| Hidden from search engines | Indexing on the store's own domain |

## Run it

Open `index.html` in a browser, or serve the folder with any static server.

<details>
<summary>خلاصهٔ فارسی (Persian summary)</summary>

<div dir="rtl">

طرح پیشنهادی بازطراحی صفحهٔ اصلی یک فروشگاه شارژر خودرو برقی، به فارسی و انگلیسی.

این صفحه فروشگاه رسمی نیست و سروری به آن وصل نیست. سبد خرید فقط تعداد را می‌شمارد و سفارش یا پرداختی انجام نمی‌شود.

</div>

</details>

## License

The code is available under the [MIT License](LICENSE). The Chargerchi name, product photos, article images, and trust seal belong to their owners and are not covered.
