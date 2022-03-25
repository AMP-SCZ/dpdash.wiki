DPdash was originally built to show numeric data only. With recent enhancements, now it can also show string data e.g. download date, subject IDs etc. To accommodate strings, its [cell width](https://github.com/AMP-SCZ/dpdash/commit/5912c666e359511a21fa518e0dfa127888f7e044) has been increased. In this tutorial, we shall describe how to make a dashboard showing:

* existence of files
* subject IDs
* download date

---

### Recap of DPdash compatible files and configuration

* DPdash [importer](https://github.com/AMP-SCZ/dpimport) only recognizes CSV files named as `{Study}-{Subject}-{Assessment}-day{D1}to{D2}.csv`.
* Column headers in the CSV files are the variable names visualized in DPdash.
* Each CSV file must include `| day | reftime | timeofday | weekday |` columns even if they are empty.
* The `Assessment` makes its way to the `Assessment` field and any column header makes its way to the `Variable` field in the configuration:

![image](https://user-images.githubusercontent.com/35086881/152662470-cba00e83-1db8-4ec3-abc1-78e3844aaf59.png)

---

### Steps for viewing status of files

We shall construct CSV files with columns representing status of files. For project-level files, we shall have `1, 2, 3, ...` under `day` column so each subject's status appears in one column in DPdash plots. The steps for this task are detailed below:

##### 1. Make subject-level CSV files with each subject's files status



Let `LA` be the site aka `Study` name and `flowcheck` be an arbitrary `Assessment` name. Then the DPdash compatible file name is:

`LA-LA00006-flowcheck-day1to1.csv`

> day,reftime,timeofday,weekday,actigraphy_processed_GENERAL,actigraphy_processed_PROTECTED,actigraphy_raw_PROTECTED,actigraphy_ss_processed_GENERAL,actigraphy_ss_processed_PROTECTED,actigraphy_ss_raw_PROTECTED,eeg_processed_GENERAL,eeg_processed_PROTECTED,eeg_raw_PROTECTED,eeg_ss_processed_GENERAL,eeg_ss_processed_PROTECTED,eeg_ss_raw_PROTECTED,interviews_processed_GENERAL,interviews_processed_PROTECTED,interviews_raw_PROTECTED,interviews_ss_processed_GENERAL,interviews_ss_processed_PROTECTED,interviews_ss_raw_PROTECTED,mri_processed_GENERAL,mri_processed_PROTECTED,mri_raw_PROTECTED,mri_ss_processed_GENERAL,mri_ss_processed_PROTECTED,mri_ss_raw_PROTECTED,surveys_processed_GENERAL,surveys_processed_PROTECTED,surveys_raw_PROTECTED,mtime,site

> 1,,,,0,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,1,0,0,1,0,0,1,2021-12-15,LA


Execute [subject_files_status_for_dpdash.py](https://github.com/AMP-SCZ/utility/blob/8411fde309913b080467a2a5cecb487d78d68bfd/subject_files_status_for_dpdash.py) to generate the above files. PHOENIX directory is defined in the script. In future, we shall provide it from the command line.



##### 2. Make project-level csv files combining the above subject-level files

Again, let `files` be the combined `Study` name and `flowcheck` be the `Assessment` name from before. Then the DPdash compatible file name is:

`files-LA-flowcheck-day1to9999.csv`

> day,reftime,timeofday,weekday,actigraphy_processed_GENERAL,actigraphy_processed_PROTECTED,actigraphy_raw_PROTECTED,actigraphy_ss_processed_GENERAL,actigraphy_ss_processed_PROTECTED,actigraphy_ss_raw_PROTECTED,eeg_processed_GENERAL,eeg_processed_PROTECTED,eeg_raw_PROTECTED,eeg_ss_processed_GENERAL,eeg_ss_processed_PROTECTED,eeg_ss_raw_PROTECTED,interviews_processed_GENERAL,interviews_processed_PROTECTED,interviews_raw_PROTECTED,interviews_ss_processed_GENERAL,interviews_ss_processed_PROTECTED,interviews_ss_raw_PROTECTED,mri_processed_GENERAL,mri_processed_PROTECTED,mri_raw_PROTECTED,mri_ss_processed_GENERAL,mri_ss_processed_PROTECTED,mri_ss_raw_PROTECTED,surveys_processed_GENERAL,surveys_processed_PROTECTED,surveys_raw_PROTECTED,mtime,site,subject_id

> 1,,,,0,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,1,0,0,1,0,0,1,2022-02-04,LA,LA00006

> 2,,,,0,0,0,0,0,0,0,0,1,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,2022-02-04,LA,LA00012

> 3,,,,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,2022-02-04,LA,LA49125

Execute [project_files_status_for_dpdash.py](https://github.com/AMP-SCZ/utility/blob/8411fde309913b080467a2a5cecb487d78d68bfd/project_files_status_for_dpdash.py) to generate the above files.

##### 3. Generate metadata

For each `Study` files imported to DPdash, a corresponding `{Study}_metadata.csv` file should also be imported. If not, some DPdash functionalities will not work. So far we have defined two studies--`LA` and `files`. Their corresponding metadata files are:

`LA_metadata.csv`

```
Subject ID,Active,Consent,Study
LA00006,1,-,LA
LA00012,1,-,LA
LA49125,1,-,LA
```

`files_metadata.csv`

```
Subject ID,Active,Consent,Study
LA,1,-,files
```

`project_files_status_for_dpdash.py` will already generate the desired metadata. The `-` under consent dates are exploited to vanish top X-axis dates in DPdash graphs. Any valid dates under consent dates will bring back the top X-axis dates in DPdash graphs.


##### 4. Import to DPdash

Import all of the above to DPdash. [dpimport_data.sh](https://github.com/AMP-SCZ/utility/blob/8411fde309913b080467a2a5cecb487d78d68bfd/dpimport_data.sh) have good examples of import commands.

##### 5. Make configuration

This is the other tricky part of this process. We need to carefully define the configurations in DPdash so it can parse the CSV files and generate proper graphs. [Recap of DPdash compatible files and configuration](Recap-of-DPdash-compatible-files-and-configuration) section explains how `Assessment` and `Variable` are defined in the configuration. Another important note is that you would not have any control over the color of strings in DPdash plots. So it is okay to define their min-max as `[0,1]` e.g. `Row 1` in the above snapshot.

##### 6. Visualize

![LA_files](https://user-images.githubusercontent.com/35086881/152661751-cd8ef744-2b04-44bb-ae5f-67f5c022996c.JPG)

In this visualization, green means `1` i.e. file(s) exist for the data named in first column. Light green means vice-versa.