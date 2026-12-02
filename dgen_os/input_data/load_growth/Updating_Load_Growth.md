# Updating And Using Load Profiles From EIA Annual Energy Outlook

Requirements:
- CSV file of EIA Annual Energy Outlook load growth projection of interest.
    - **Note:** If you follow method one below, your file should only contain ***one*** scenario for the model to use otherwise multiple will be applied to the agent and cause the model to break. If you follow method two, you can have multiple scenarios in the table, you will just define which one for the model to follow using the input scenario sheet.

- Ensure the CSV files follow the same formatting and contains the same columns as the previous versions of the load growth files used by the dGen model. These columns are:

`'year', 'sector_abbr', 'nerc_region_desc', 'nerc_region_abbr', 'load_growth_scenario', and 'load_multiplier'`

- The `county_nerc_join_aeo2022.csv` file used in Method One can be found in the SQL database under the `diffusion_shared` schema and exported as a CSV for local use.

Method One: Directly in The Model Repository (Requires Raw Dataset Processing) 
--------------------------------------------------------------------------------
1. Use the `county_nerc_join_aeo2022.csv` file in the `load_growth` folder to add the column `county_id` based on the `nerc_region_abbr` column in the AEO load growth CSV file of interest.

2. Adding the `county_id` column to the load growth file will expand the load growth file to now have the data for all counties contained in each nerc region. For example, the file `load_growth_projections_aeo26_cb2026.csv` originally contained 3,700 rows, after linking the `county_id` to each `nerc_region_abbr` value, the file now has 460,132 rows. 
    - If you would only like to expand the data for a specific location, you can pre-process the load growth file to only contain the relevant area and then add in the county_id column as described above. 

3. Place the new load growth file into the `load_growth` folder in the `input_data` directory. 

4. In `dgen_model.py`, under the "Ingest Scenario Environmental Variables" section, update the load growth variable definition to be:
    
    `load_growth = iFuncs.import_table(scenario_settings, con, engine, owner,input_name='load_growth', csv_import_function=None)`

5. Update the input sheet for the "Load Growth Scenario" to now be "User Defined" and in the adjacent column, enter the name of your load growth file.

6. The model will now use this load growth file instead of the load growth table from the SQL database.

Method Two: Directly in The SQL Database (Requires Database to be Fully Set up)
-------------------------------------------------------------------------------

1. Upload the EIA Annual Energy Outlook load growth CSV file of interest into the SQL database as a new table  under the 'diffusion_shared' schema.
    - Open `diffusion_shared` > right click 'Tables' > 'Create' > 'Table'
    - Under 'Columns', select the `diffusion_shared.aeo_load_growth_projections` from the drop down menu for which table to inhereit columns from. **Note:** it is important that your new load growth table contain the same exact columns as the original version.
    - You can use whatever name you prefer for this table. Keep note of the table name you use for this file. By default, the model uses the table `aeo_load_growth_projections`. You can use this name for your table as well, but you will need to rename the original first before uploading your new load growth file. 

2. If you are using a unique name for the new load growth dataset, you will need to update the `Views` defined in the `diffusion_shared` schema to point to the new load growth schema name.

    - Open the `Views` drop down under `diffusion_shared`.
    - Right click 'load_growth_to_model' > 'Properties' > 'Code'.
    - Change anything that says 'aeo_load_growth_projections' to the name you chose when uploading the load growth file as a new table (above).
    - Click 'Save' and refresh the database for the changes to apply.

3. In the dGen model, update the input scenario sheet to point to the load growth scenario you would like the model to use from the load growth file you are now using in the database.
    - E.g., in the input scenario sheet, the original default load growth scenario is 'AEO2019 Reference'. If your new load growth dataset had 'AEO2022 Reference' you can enter this in the input scenario sheet instead. Ensure you have the correct spelling as what in reflected in your load growth dataset.