## Input data
[USA011.json](https://github.com/user-attachments/files/30754066/USA011.json)

**Note:** In this json file all the parameters have been entered. If you want to try the function of Petrichor you can replace the value with `null`.

[USA011_calibration.csv](https://github.com/user-attachments/files/30675843/USA011_calibration.csv)

[USA011.csv](https://github.com/user-attachments/files/30675844/USA011.csv)

**Note:** The orginal input file of USA001 doesn't have any valid temperature, humidity or precipitation data. So ERA5_land gap filling function is required. You can refer to: [Configuring ERA5_land gap filling](https://github.com/Passionfruit-ming/Petrichor/wiki/How-to-use-Petrichor#additional-configuring-era5-land-gap-filling) .

If you don't want to use this function you can put this file:
[USA011_2010-06-03_2017-09-14_2m_dewpoint_temperature_2m_temperature.csv](https://github.com/user-attachments/files/30755679/USA011_2010-06-03_2017-09-14_2m_dewpoint_temperature_2m_temperature.csv)
in `cache\era5_land_timeseries\` folder. Petrichor will read it automatically。