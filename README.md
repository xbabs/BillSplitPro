# BillSplitPro

A minimal bill‑splitting app that lets friends scan items, apply tips/taxes, and settle up fairly.

## Features
- Split by item, percentage, or evenly
- Optional service charge, VAT/tax, and tip
- Export/share summary as image or CSV

## Tech
- Python + Streamlit (suggested) or Node + Express (alternative)
- Simple CSV/SQLite persistence

## Roadmap
- [ ] OCR receipts (pytesseract)
- [ ] Multi‑currency
- [ ] Payment links (Stripe/PayPal)

## Contributing
PRs welcome! For larger changes, open an issue first.

## License
MIT (recommended). Add a `LICENSE` file.

## Quickstart (Streamlit)
```bash
pip install -r requirements.txt  # create one with streamlit, pandas
streamlit run app.py
