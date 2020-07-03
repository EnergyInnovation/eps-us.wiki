Every year or so, it may be desirable to advance the first simulated year in the EPS.  For example, in the U.S. EPS, a lot of input data come from the U.S. EIA's Annual Energy Outlook, which tends to only include one historical year (e.g. AEO 2020 only includes data going back to 2019).  Since the EPS requires input data for each year it simulates, updating to a newer version of the Annual Energy Outlook may necessitate advancing the first simulated year.

The tasks required to advance the first simulated year are:

In `InputData`:

1. Update the first simulated year specified in `plcy-schd/IT`

2. In `elec/CCaMC`, ensure that the capital costs (`CCaMC-BCCpUC`) for onshore wind, solar PV, and offshore wind have non-zero data in the first simulated year.  (For these three technologies, zeroes in years after the first simulated year indicate the model should use endogenous learning curves to calculate capital costs, while filling these columns with data overrides endogenous learning.)  The formulas should allow you to drag to fill down by one cell in each of these three columns.  Then, you may safely delete the row for the year that used to be the first simulated year.

Editing `EPS.mdl`:

3. Open the "Subscripts" control panel and edit the `Future Year` subscript.  Change the range to start with the new, first simulated year.

4. In the variables `BAU RPS Percentage by Year` and `RPS Percentage by Year from Policy Setting`, delete the equation that references the former first simulated year, so that the first equation is the one for the new first simulated year.

5. In the variable `Numerical Future Year Definitions`, delete the row for the former first simulated year.

For each Excel file in `InputData/plcy-schd/FoPITY`:

6. Update the Excel file to use policy schedules that start with the first simulated year.  To avoid breaking the formulas on the blue output tabs, the best way to do this is to:
    - Delete the column for the former first simulated year in the blue `FoPITY-X` tab (where X is the schedule number you are editing).
    - Delete columns B and C (named `Year` and `Imp %`) from the blue `FoPITY-X-WebApp` tab.
    - On the green `Set Schedules Here` tab, **use only copy-and-paste and typing** (i.e. do not cut-and-paste nor select and drag blocks of cells) to ensure that the new first simulated year appears in the "Pair 2" column for all policies, and the policy schedules are specified correctly in subsequent columns. (It is okay if the R&D policy S-curves don't quite reach 1 in the final year - we will tweak them in the next step.) If a policy doesn't start phasing in until the second or third year of the model run, it's best to maintain that, by incrementing the year when the policy starts phasing in. Once you are happy with the schedules, delete the "Pair 1" column, then renumber the header row such that it again starts with "Pair 1" and counts up by ones.
    - Adjust the S-curve parameters on the `About` tab such that the S-curve continues to have a smooth shape and end near 1.  If the curve is slightly short of 1 in 2050, try slightly increasing the `L` parameter.  If the inflection point is too late in the model run, try making the `Xo` parameter slightly less negative.
    - You can copy from the `Set Schedules Here` tab from one `FoPITY` Excel file to another, but remember that schedule values for the R&D policies and the Exogenous GDP Adjustment are formulas, so be careful not to introduce external links into the Excel file.

Input data updates:

7. Update all variables that contain "Start Year" values, or which reference the start year in formulas.  (`Start Year` refers to the year prior to the first simulated year.)  These include:
    - `trans/BCDTRtSY`
    - `trans/SYBSoEVP`
    - `trans/SYFAFE`
    - `trans/SYVbT`
    - `elec/CCaMC` (onshore wind, solar PV, offshore wind capital costs, if you merely dragged the formulas and didn't update the cost data above)
    - `elec/SYC`
    - `elec/SYGBSC`
    - `elec/SYSoCCtaSC`
    - `bldgs/SYCEU`
    - `bldgs/SYDEC`

8. [Optional] Update other input variables for which you have updated data.  This may include both non-time-series variables (for instance, the O&M costs in `elec/CCaMC`) and time series variables (such as most of the energy use variables).  This step is not required simply to advance the first simulated year, but it is often best to update to the latest version of input data sources at the same time as the start year is advanced.

9. [Optional] Update the reference scenario settings.  It is likely that the reference scenarios now fail to hit the specific emissions targets they were designed to hit, since the policies now start taking effect a year later.  (However, if the BAU emissions trajectory has improved due to input data updates, it is possible the scenarios are still sufficient or even are too strong.)  Assess how the scenarios now perform and adjust policy settings if appropriate.  Overwrite the old `.cin` files for each reference scenario you update.