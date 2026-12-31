# Bad frames files

Bad frames files specify the "frames", i.e., an exact extension, camera,
polarization state, that are and should be set to NaNs. The rest of the pipeline
will treat them as missing data and the file will process normally, though with
fewer values, if possible. For waves files, any bad frame will make that
wavelength unable to be processed.

There are two formats for bad frames files: .csv and .dat. They are in the
badframes directory specified by the config file. They are named
YYYYMMDD.ucomp.badframes.{csv,dat}.

In both of the these files, there are variables on each line specifying:

- `camera` is camera index of the bad frame, either 0 (RCAM) or 1 (TCAM)
- `frame extension` is the extension number of the bad frame, 1 to n_extensions
- `polstate` is the index of the polarizaton state, 0 to 3


## CSV files (old format)

Each line of the .csv file looks like:

```
filename, camera, frame extension, polstate
```


## DAT files (new format)

Each line of the .dat file looks like:

```
filename, polstate, camera, frame extension, filetype, reason for failure, + more info
```

For .dat files only:

- `filetype` is the DATATYPE, e.g., sci, flat, dark, cal
