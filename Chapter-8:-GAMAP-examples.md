NOTE: Please see the [\"GAMAP Tips and Tricks\" page on the GEOS--Chem
wiki](http://wiki.geos-chem.org/GAMAP_tips_and_tricks) for many more
useful examples!

This section presents some \"screen shots\" (created with
[SCREEN2PNG](by_category/Graphics.html#SCREEN2PNG)) and the GAMAP
commands used to generate them. These examples were produced in one
session, so commands that were issued in between GAMAP calls remain
valid for subsequent examples.

Also, please note that there are some GAMAP example routines (located in
the [gamap2/examples] directory) that you may find useful.
These routines illustrate several of GAMAP\'s powerful plotting
features.

[CTM_EXAMPLES](https://github.com/geoschem/gamap-manual/tree/main/doc/by_category/GamapExamples.html#CTM_EXAMPLES)

General plotting examples

[EXAMPLE_OVERPLOT](https://github.com/geoschem/gamap-manual/tree/main/doc/by_category/GamapExamples.html#EXAMPLE_OVERPLOT)

Overplot data atop an existing map

[EXAMPLE_POLAR](https://github.com/geoschem/gamap-manual/tree/main/doc/by_category/GamapExamples.html#EXAMPLE_POLAR)

Examples with polar plots

[EXAMPLE_TVMAP](https://github.com/geoschem/gamap-manual/tree/main/doc/by_category/GamapExamples.html#EXAMPLE_TVMAP)

Examples with CTM_PLOT and TVMAP routines

[EXAMPLE_ND48_ND49](https://github.com/geoschem/gamap-manual/tree/main/doc/by_category/GamapExamples.html#EXAMPLE_ND48_ND49)

Examples reading in GEOS--Chem timeseries data

[EXAMPLE_ANIM_TS](https://github.com/geoschem/gamap-manual/tree/main/doc/by_category/GamapExamples.html#EXAMPLE_ANIM_TS)

Animation example with GEOS--Chem timeseries data

[EXAMPLE_MANIP_4D](https://github.com/geoschem/gamap-manual/tree/main/doc/by_category/GamapExamples.html#EXAMPLE_MANIP_4D)

Examples in manipulating 4D data blocks

# 8.1 Longitude-latitude tracer map for a single model vertical

[[https://github.com/geoschem/gamap-manual/doc/img/fig_8_1.png|alt=Figure_8.1]]

Let us use the WHITE--BLUE custom colortable:

```console
IDL> myct, /WhBu
```

Start GAMAP with the following command:

```console
IDL> gamap, 'IJ-AVG-$', file="myfile.bpch", tracer=2
```

where `myfile.bpch` is a binary punch file containing output from a global
model simulation. As described in Chapter 3, you will be presented with
a list of data blocks to choose from. GAMAP will ask you to select a
data block from this list.

```console
Enter S as first character to save data blocks.
Select data records. Example: 1,3-9,20
(default : 1, Q=Quit, S=Save)
```

Select the first available data block. GAMAP will then ask you to
specify the vertical level to plot

```console
Enter level or level range (default : 1..30, Q=Quit)
```

Let\'s plot the surface level. Type 1 and then hit RETURN. GAMAP will
then ask you to specify the longitude range:

```console
Enter longitude or longitude range (default : -182.50..177.50, Q=Quit)
```

Here, you may specify a range of longitudes to plot or hit RETURN to
accept the default range. We want to make a global plot, so at this
point just hit RETURN.

Finally, GAMAP will ask you for the latitude range:

```console
Enter latitude or latitude range (default : -88..88, Q=Quit)
```

Once again, since we want to create a global map, just hit RETURN to
select the global defaults. NOTE: Because GEOS--Chem as well as some
other CTM\'s have half-polar boxes (i.e. the polar boxes are 1/2 as big
in latitude as elsewhere on the globe), then it is often not possible to
plot the polar boxes without mis-matching the pixel grid with the
overlaid map. The simple solution is just to avoid plotting the grid
boxes at -90 and +90 degrees latitude. This is why the default latitude
range is -88 to 88.

Now that we have selected the longitude, latitude, and altitude range to
plot, GAMAP will ask you if you want to average or sum the data block
over any dimensions. You will be prompted with:

```console
% Selected data is 2-D [ Longitude,Latitude ].
Do you want to average or total the data?
(0=No averaging, 1=lon, 2=lat, 4=alt, 8=Total, Q=Quit, Default=0)
```

Since we want to plot a single vertical level, no further averaging or
summing is needed. HitRETURN to accept the default value of \"No
averaging\". Since we will be making a 2-dimensional plot (longitude,
latitude), you have many plot options from which to choose. GAMAP will
prompt you with:

```console
Select 2-D Plot Type:
--------------------
  0 = B/W Contour lines
  1 = Colored contour lines
  2 = Filled contours
  3 = Smooth Pixel Plot
  4 = Coarse Pixel Plot <---  Default

Your Choice ==>
```

The first time you start GAMAP, the default 2-dimensional plot type will
be \"4: Coarse Pixel Plot\". This produces plots with a different color
value per grid box. Let\'s opt for something a little bit nicer. Choose
option #3 \"Smooth Pixel Plot\" and hit RETURN.

GAMAP will then ask you if you want to perform some unit conversion on
the data before the final plot is displayed. You will see a prompt such
as this:

```console
Units: ppbv
Enter new unit for all (Q=Quit, default: don't touch)
```

Hit RETURN to accept the default unit of ppbv. NOTE: Not all unit
conversions were implemented. GAMAP can handle simple unit conversions
such as pptv to ppbv and vice-versa, or molec/cm2/s to Tg. If you need
to do more complicated unit conversions, it may be worthwhile to write
your own code.

As described in Chapter 3, depending on how you have your gamap.defaults
file set up, GAMAP may also ask you if you want to save to various file
formats, including JPEG, PNG, TIFF, etc. You can reply with Y or N to
each question (or type RETURN to accept the default value). Also, after
the plot is created, GAMAP may ask you if you want to save the plot to
PostScript format.

NOTE: For clarity, in the examples below we will omit the GAMAP prompts
which ask you if you want to save the plot to a graphic file format
(JPEG, PNG, etc) or to a PostScript file. These are pretty
self-explanatory.

# 8.2 Longitude-latitude tracer map, averaging over 10 vertical levels

[[https://github.com/geoschem/gamap-manual/doc/img/fig_8_2.png]|alt=Figure_8.2]]

This above plot is similar to that of Chapter 8.1], only instead
of a single level, we are averaging data over 10 vertical levels.

Let\'s change the color table to MODIFIED SPECTRUM, and lets\' stretch
the number of colors to 50:

```console
IDL> myct, /modspec, ncolors=50
```

Start GAMAP with the following command:

```console
IDL> gamap, 'IJ-AVG-$', /nofile, tracer=2
```

Since we have previously read frommyfile.bpch in the previous example,
we do not have to specify the file name again. GAMAP keeps the data
block information in memory between successive calls. We can now use the
/nofile switch to indicate that we are going to read from a previously
stored file.

Select the first available data block and fill in the following values.
(BOLDFACE type denotes data values that are to be typed in response to a
GAMAP prompt:

```console
Enter level or level range (default : 1..30, Q=Quit) 1 10

Enter longitude or longitude range (default : -182.50..177.50, Q=Quit) RETURN

Enter latitude or latitude range (default : -88..88, Q=Quit) RETURN

Do you want to average or total the data?
(0=No averaging, 1=lon, 2=lat, 4=alt, 8=Total, Q=Quit, Default=0) 4
```

```console
Select 2-D Plot Type:
--------------------
  0 = B/W Contour lines
  1 = Colored contour lines
  2 = Filled contours
  3 = Smooth Pixel Plot <---  Default
  4 = Coarse Pixel Plot

Your Choice ==> RETURN
```

The averaging type 4 will average the data over the altitude dimension.
A flag of 1 will average the data over longitudes (to produce a zonal
mean plot) and a flag of 2 will average over latitudes (to produce a
meridional mean plot).

You may also total data over the longitude, latitude, or altitude
dimensions by adding the value \"8\" to the corresponding averaging
flag. For example, to total over longitudes, use a flag of 9 ( = 8 + 1).
To total over latitudes, use a flag of 10 ( = 8 + 2). To total over
altitudes, use a flag of 12 ( = 8 + 4).

You may also average or total over more than one dimension at the same
time. To have GAMAP print the total of the data over longitude,
latitude, and altitude dimensions, use a t

Also note that \"3: Smooth Pixel Plot\" is now the default 2-D plot
type, since this is what we used in the previous example (see [Chapter
8.1](#8.1)). GAMAP remembers the values that you used from a previous
call. Then you only need to hit RETURN in order to select the same value
as last time. This is a great timesaver.

# 8.3 Longitude line plot of data averaged over latitude and altitude

[[https://github.com/geoschem/gamap-manual/doc/img/fig_8_3.png]|alt=Figure_8.3]

With GAMAP you can average (or total) in more than one dimension at the
same time. The above plot is a line plot (using the same data as in
[Chapter 8.2](#8.2)) which has been averaged over both latitude and
altitude. To produce this plot, start GAMAP with the folowing command:

```console
IDL> gamap, 'ij-avg-$', /nofile, tracer=2
```

GAMAP will then present you with a list of data blocks to select from.
Pick the same one as in Chapter 8.2. Then respond as listed
below to the following GAMAP prompts:

```console
Enter level or level range (default : 1..30, Q=Quit) 1 10

Enter longitude or longitude range (default : -182.50..177.50, Q=Quit) RETURN

Enter latitude or latitude range (default : -88..88, Q=Quit) -90 90

Do you want to average or total the data?
(0=No averaging, 1=lon, 2=lat, 4=alt, 8=Total, Q=Quit, Default=0) 6
```

GAMAP will respond with:

```cpmsp;e
%Selected data is 1-D. Data averaged over [Latitude,Altitude].
%GAMAP will create a line plot.
```

in order to give you confirmation that we have averaged the 3 dimensions
down to 1 dimension. Because we wanted to average over two dimensions
(lat, alt) at once, we need to sum the averaging flags. Averaging over
latitude is denoted by a flag of 2 and averaging over altitude is
denoted by a flag of 4. Adding these together, we get a flag of 6, which
is the value that must be specified when GAMAP asks if you want to
average or total the data.

NOTE: Here we also have specified a latitude range of -90 to 90. This is
OK, since we are not plotting a longitude-latitude map, and we don\'t
have to worry about 1/2 size polar boxes.

# 8.4 Polar plot with filled contours

[[https://github.com/geoschem/gamap-manual/doc/img/fig_8_4.png]|alt="Figure_8.4]]

It is also possible to make a polar plot with GAMAP. Let us use the same
data ranges as in Chapter 8.3

First we\'ll change the color table to WHITE--GREEN--YELLOW--RED with
the following call to MYCT:

```console
IDL> myct, /WhGrYlRd
```

Start by calling GAMAP with:

```console
IDL> gamap, /nofile, /polar
```

The default is to plot the map with grid lines, latitude labels, and
longitude labels. If you wish to suppress the latitude and longitude
labels, type:

```console
IDL> gamap, /nofile, /polar, /nogxlabels, /nogylabels
```

And this will just plot the grid lines. To suppress the grid lines,
latitude labels, and longitude labels, type:

```console
IDL> gamap, /nofile, /polar, /nogxlabels, /nogylabels, grid=0
```

Then reply as listed below to the following GAMAP prompts:

```console
Enter level or level range (default : 1..30, Q=Quit) 1 10

%GAMAP: Lon is automatically set to [-180, 180] for polar plot

Enter latitude or latitude range (default : -90..90, Q=Quit) 0 90

Do you want to average or total the data?
(0=No averaging, 1=lon, 2=lat, 4=alt, 8=Total, Q=Quit, Default=0) 4
```

We selected to plot the entire Northern Hemisphere (0 to +90 degrees).
You may also select to plot a smaller subset of the Northern Hemisphere
(say +30 to +90 degrees), or the Southern Hemisphere (0 to -90 degrees).
We are also averaging the 10 vertical levels in altitude, so we have
chosen an averaging flag of 4.

For polar plots, it is not possible to select pixel plots. You can
select from the following contour plot options:

```console
Select 2-D Plot Type:
--------------------
  0 = B/W Contour lines
  1 = Colored contour lines
  2 = Filled contours <---  Default

Your Choice ==> 2
```

Pick filled contours (option 2) and then hit return. Your plot will look
like the one pictured above.
