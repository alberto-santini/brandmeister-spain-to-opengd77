# Brandmeister Spanish Repeaters to OpenGD77 Codeplug

Tries to fetch accurate information on Brandmeister's Spanish repeaters and creates an OpenGD77 Codeplug from it.

* The resulting `.csv` files can be transformed into a codeplug and uploaded to a radio using OpenGD77 CPS Manager.
These files are in the `new-files` directory.
* The `current-files` directory is a codeplug I received from another OM, which I use as a base.
* The `working-files` directory contains intermediate files, regenerated each time the script is called.

Run the notebooks in order to replicate the entire process.

By default, the code uses Nominatim (free API) for reverse geocoding, but you can also use Google Maps.
In this case, you will need a Google Maps API key, which you should store in `.env` with key `GOOGLE_MAPS`.
You will also have to uncomment the relevant code in the `get_geo_data` function in Notebook 02.

## License

This software is released under the GPLv3 License, see `LICENSE`.
