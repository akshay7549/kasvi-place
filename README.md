# Kasvi Place

A Flask hotel website project with room listings, a booking flow, a contact form and an admin panel.

- [Try the sample booking demo](https://theakshaydev.space/kasvi-place-demo/)
- [Open the original Flask site](https://kasvi-place.onrender.com/)

The portfolio demo lets visitors explore rooms and preview a sample booking. It does not send reservations.

## Run locally

From the repository root, create and activate a Python virtual environment, then run:

```sh
python -m pip install -r requirements.txt
python -m flask --app app run
```

Open the local address printed by Flask. The application entry point is [app.py](app.py). The project uses Flask, Tailwind CSS and SQLite.
