## Input data
[USA011.json](https://github.com/user-attachments/files/30754066/USA011.json)

**Note:** In this json file all the parameters have been entered. If you want to try the function of Petrichor you can replace the value with `null`.

[USA011_calibration.csv](https://github.com/user-attachments/files/30675843/USA011_calibration.csv)

[USA011.csv](https://github.com/user-attachments/files/30675844/USA011.csv)

**Note:** The orginal input file of USA001 doesn't have any valid temperature, humidity or precipitation data. So ERA5_land gap filling function is required. You can refer to: [How to configure ERA5_land gap filling](https://github.com/Passionfruit-ming/Petrichor/wiki/How-to-use-Petrichor#additional-configuring-era5-land-gap-filling) .

If you don't want to use this function you can put this file:
[USA011_2010-06-03_2017-09-14_2m_dewpoint_temperature_2m_temperature.csv](https://github.com/user-attachments/files/30755679/USA011_2010-06-03_2017-09-14_2m_dewpoint_temperature_2m_temperature.csv)
in `cache\era5_land_timeseries\` folder. Petrichor will read it automatically。

## Outputs 
### data
[nmdb_station_counts.txt](https://github.com/user-attachments/files/30675925/nmdb_station_counts.txt)

[run_metadata.json](https://github.com/user-attachments/files/30675927/run_metadata.json)

[stats_describe.csv](https://github.com/user-attachments/files/30675929/stats_describe.csv)

[timeseries_daily_mean.csv](https://github.com/user-attachments/files/30675932/timeseries_daily_mean.csv)

[timeseries_full.csv](https://github.com/user-attachments/files/30675934/timeseries_full.csv)

[timeseries_monthly_mean.csv](https://github.com/user-attachments/files/30675936/timeseries_monthly_mean.csv)

[timeseries_yearly_mean.csv](https://github.com/user-attachments/files/30675937/timeseries_yearly_mean.csv)

### figures
<img width="4500" height="900" alt="quicklook" src="https://github.com/user-attachments/assets/f7c9365e-7f1f-4d6f-83fc-ea3e02316ef6" />

<img width="3600" height="300" alt="factor_humidity" src="https://github.com/user-attachments/assets/68183f1b-15fb-47c2-a5c0-af2dc87f3448" />

<img width="3600" height="330" alt="factor_intensity" src="https://github.com/user-attachments/assets/d3310256-ae9f-46a0-9744-13646a3a8145" />

<img width="3600" height="330" alt="factor_pressure" src="https://github.com/user-attachments/assets/f3107228-f958-4702-951e-6b92e01598de" />

<img width="3600" height="330" alt="factor_vegetation" src="https://github.com/user-attachments/assets/cfa6149b-11a8-4685-809a-7712e9e5b57f" />

<img width="3600" height="330" alt="raw_vs_humidity" src="https://github.com/user-attachments/assets/6c95aa53-9a81-4ba6-86f0-59c841c402dc" />

<img width="3600" height="330" alt="raw_vs_intensity" src="https://github.com/user-attachments/assets/a5dfbb4d-0b36-4bdc-afea-262dafe5b7b4" />

<img width="3600" height="330" alt="raw_vs_pressure" src="https://github.com/user-attachments/assets/79c875f5-75cb-4461-8ac5-25df04c10316" />

<img width="3600" height="330" alt="raw_vs_vegetation" src="https://github.com/user-attachments/assets/73cf4e85-ae87-4460-828c-fd1d3ef4d938" />

<img width="4200" height="360" alt="pressure_series" src="https://github.com/user-attachments/assets/b7666eca-afc9-4715-8b8e-387089ffe279" />

<img width="4200" height="360" alt="rhov_series" src="https://github.com/user-attachments/assets/af90b181-e7d5-4c58-b2ee-c384f676c692" />

<img width="4500" height="330" alt="soil_moisture_colourts" src="https://github.com/user-attachments/assets/74a1abd1-ed5b-4432-a20b-4f3d94d21ca2" />

<img width="4500" height="360" alt="soil_moisture_hourly_unsmoothed" src="https://github.com/user-attachments/assets/37cae1be-9cde-4438-a853-6145d58adeef" />

<img width="4500" height="1000" alt="soil_moisture_multiscale" src="https://github.com/user-attachments/assets/e9fabe5d-76c5-4f5a-a68d-3a23f931fc92" />

<img width="640" height="480" alt="USA_USA011Relative_Error_Plot" src="https://github.com/user-attachments/assets/2269f31f-7ee4-4979-9348-167f2e26e816" />

### logs
[site_summary.txt](https://github.com/user-attachments/files/30675969/site_summary.txt)
