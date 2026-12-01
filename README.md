# Airbnb Mohali Analytics Dashboard (Streamlit)

**Data note:** Inside Airbnb has no Mohali data, so `mohali_airbnb_cleaned.csv` is a **simulated** dataset (600 listings) modelled on Mohali/Tricity areas: Phases, Sectors, Aerocity/Airport Road, Kharar/Sunny Enclave and Zirakpur/VIP Road. Prices are in ₹ per night. Coordinates and prices are approximate and illustrative, not real listings. Say this clearly in your portfolio write-up, and swap in real data (e.g. your own scraped or collected listings) using the same columns if you get it.

## Run
```
pip install -r requirements.txt
streamlit run app.py
```
Keep `app.py`, `requirements.txt` and `mohali_airbnb_cleaned.csv` in the same folder / GitHub repo, then deploy on share.streamlit.io.

## Key columns
zone, locality, latitude, longitude, room_type, price (₹), price_bucket, number_of_reviews, value_score (reviews per ₹1,000), is_power_host, occupancy_pct
