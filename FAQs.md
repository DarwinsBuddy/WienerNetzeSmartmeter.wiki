Thanks for all of the interest this project has gained and also for your ideas and feedback.

## [How often are the sensors updated?](#update-frequency)
This integration uses the Wiener Netze B2C API, which serves **at earliest** your smart meter readings
in the morning at the **day after your consumption**. The integration checks every hour if new data is available and will update
automatically. If you have a brand new smart meter give the API a few days to expose your data.

## [Why does my login not work?](#login-not-working)
Please use the login credentials you're usually using at https://smartmeter-web.wienernetze.at/ (which should be the same as for your log.wien login)
Other oauth providers are not supported yet (e.g. google, etc.)

> Note:
> Since some time we have troubles with the Wiener Netze login. A more sustainable change is hopefully coming soon. We're working on it. If you want to get more detailed updates please see: [#289](https://github.com/DarwinsBuddy/WienerNetzeSmartmeter/issues/289)


## (Since `v1.7.0`) [Why is my `_statistics` sensor not updated any longer with historical data?](#v1.7.0-breaking-changes)
We refactored the integration in order to sunset the `_statistics` sensor. Rest assured, you're still getting the historical data of your smartmeter reported. This is a breaking change though, since we now use a different `Recorder` entity for reporting the historical data to HomeAssistant.
Formerly we tracked it in
`sensor.ATXXXXXXXXXXXXXX_statistics`
now it's stored in
`wnsm:ATXXXXXXXXXXXXXX`

After upgrading to `v1.7.0.` you might want to delete your `sensor.ATXXXXXXXXX_statistics` sensor and integrate (if applicable) the `wnsm:ATXXXXXXXXXX` sensor into your energy dashboard instead.

You can check if you got your "new statistics" sensor set up properly by going to `Developer tools` -> `Statistics`.
Eventually you will just need two sensors from now on:
* `sensor.at001000000000XXX` for your daily meter readings
* `wnsm:at001000000000XXX` for your statistics data

Please make sure that you import the latter (i.e. `wnsm:....`) into your Energy dashboard and use this one for your costs sensors.

If there are any other statistics sensors present related to WNSM, you can safely delete them.

## [Why does my sensor not show, or not display information?](#sensor-not-showing)
Be sure, that your credentials are correct.
If you got your smart meter only recently, patiently wait for Wiener Netze to activate it and for them to slowly export the data to their API.

## [I opted into 15 min granularity. Can I access this data within the integration?](#quarter-hour-opt-in)
The answer to this question is complicated. Right now, Homeassistant cannot easily import historical data (See also this [discussion](https://community.home-assistant.io/t/import-old-energy-readings-for-use-in-energy-dashboard/341406)). Therefore, it is not possible to have the 15min data directly.
However, it is possible to import _statistics_, but only for 1h intervals. Thus, the current implementation makes use of the statistics import to give you at least 1h consumption data.
The handling of this data is a bit special, as it is not a simple sensor state, but stored separately.

### [Setup 1h consumption data in energy dashboard](#energy-dashboard)
[![Open your Home Assistant instance and show your Energy configuration panel.](https://my.home-assistant.io/badges/config_energy.svg)](https://my.home-assistant.io/redirect/config_energy/) 
Go to the energy configuration and select as consumption meter reading the energy sensor that ends with `_statistics`, i.e., something like `wnsm:at0010000000000000001000000000000`.
You might get a warning, that this entity is not available, but yesterday's statistic data should turn up in the energy panel.

### Use the 1h consumption data as lovelace widget
Here are some examples, how to use the 1h consumption data in various forms:

#### Show yesterday's and the day before that total consumption
This is similar to the widget you can see in the smartmeter-web:
```
type: horizontal-stack
cards:
  - type: statistic
    entity: wnsm:at0010000000000000001000000000000
    name: Gestern
    period:
      calendar:
        period: day
        offset: -1
    stat_type: change
  - type: statistic
    entity: wnsm:at0010000000000000001000000000000
    name: Vorgestern
    period:
      calendar:
        period: day
        offset: -2
    stat_type: change
```

#### [Get a graph of the hourly consumption](#graph-hourly-consumption)
Note: This graph seems to produce wrong results, when the consumption is very similar for each hour...
```
chart_type: bar
period: hour
days_to_show: 2
type: statistics-graph
entities:
  - entity: wnsm:at0010000000000000001000000000000
    name: Energy Consumption
stat_types:
  - state
```

## [How can I start over with a fresh data import?](#data-wipe)
1. Navigate to the energy configuration and remove the sensors for consumption and feed-in

![grafik](https://github.com/DarwinsBuddy/WienerNetzeSmartmeter/assets/16376109/dfcac803-47cd-4bbe-ace9-c3ce32c17885)
2. Remove statistics (recorder) data

[![Open your Home Assistant instance and show your Energy configuration panel.](https://my.home-assistant.io/badges/developer_call_service.svg)](https://my.home-assistant.io/redirect/developer_call_service/?service=recorder.purge_entities) 

    - Navigate to Developer tools -> Actions -> Recorder: Purge entities
    - Select all sensors (start with AT001)
    - Deactivate `Domains to remove` and `Entity globs to remove`
    - Select `Days to keep` and select `0 days`
    - Click on `Execute service`
![grafik](https://github.com/DarwinsBuddy/WienerNetzeSmartmeter/assets/16376109/7780a776-5c6e-4cf5-8c5d-bb40545d10ea)
4. Remove the integration
    - Navigate to [Integrationen](https://my.home-assistant.io/redirect/integrations/) and to the entry of `WienerNetzeSmartmeter`.
    - Select the 3 points for ALL entries and click `Delete`
![grafik](https://github.com/DarwinsBuddy/WienerNetzeSmartmeter/assets/16376109/a6786f46-1011-4220-93ab-75800590967e)
5. Navigate to Developer tools -> [Statistics](https://my.home-assistant.io/redirect/developer_statistics/)
    - Enter AT001 in the search above
    - For each entry, a button should appear on the right “Problems with this integration”
    - Click on it and select delete
6. Reboot HomeAssistant
7. Install the newest version with HACS
8. Reboot HomeAssistant
9. Add the integration `WienerNetzeSmartmeter` again

## [How can I add a new Smartmeter type?](#add-new-type)

What we would need is potential additional calls in the smartmeter dashboard of Wiener Netze, which may not appear on a an account not owning a PV counter.

Best way to get this:

1. access&login https://smartmeter-web.wienernetze.at/#/welcome
![welcome page](https://user-images.githubusercontent.com/490836/218052074-cfd706c4-4297-4587-8e92-7dc9535b5041.png)

2. Hit F12, select Network, Disable cache, filter for Fetch/XHR calls and reload the tab.
![calls](https://user-images.githubusercontent.com/490836/218052589-17991d05-4a54-47ae-b161-07d64f2cda67.png)

3. select and copy the response from all of the above marked calls and paste them here (anonymized) respectively. (If you have privacy concerns, we can share them on another channel, just contact me via email)
![call](https://user-images.githubusercontent.com/490836/218055046-86b9e031-e536-49ee-81a3-9f8b754e3a6e.png)

4. If there are other calls that you don't see in above screenshot please also post them with their respective responses. (Maybe we don't have all information necessary for feeding the PV sensor).

5. Create an issue with the information collected and we will have a look.

Thanks a lot for the effort. :heart: 

## [General Troubleshooting](#general-trobleshooting)

If problems still occur, a good starting point for identifying them is to activate debug logging in the integration:
1. delete the entities in the integration
2. activate the debug logging
3. add the entities again using Add entry
4. deactivate the debug logging - a log should be downloaded automatically
5. post the relevant parts, i.e. error messages etc. here
![wnsm_integration](https://github.com/DarwinsBuddy/WienerNetzeSmartmeter/assets/16376109/9920f115-1f31-4db1-8ef0-776b92617f5e)

## [Deprecated information](#deprecated)
<details>
  <summary>(deprecated since `v1.7.0`) Why is my `_statistics` sensor marked as `inactive`?</summary>
Since we scrape the WienerNetze API once a day (as it's not delivering real-time, but batch data) we had to find a solution to retroactively import data into home assistant. Since there is no official API for that @reox got creative and came up with injecting the individual entries into the persistence layer of HA by using [recorder](https://www.home-assistant.io/integrations/recorder/).
But this forces us to never set the `_statistics` sensor active, as it would not be possible to add retroactively entries from that point on. Thus we decided to go for a double track solution: The live sensor for daily data that can be used for applications in HA that require an active sensor, but not necessarily historical data, and the `_statistics` sensor for historical data to sift through in your *Energy* dashboard.
</details>