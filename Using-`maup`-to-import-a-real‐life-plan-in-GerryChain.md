# Using `maup` to import a real-life plan in GerryChain

> :warning: **Warning:** These documents are out-of-date. Please proceed with caution.

To generate an ensemble of districting plans using GerryChain, we need a
starting point for our Markov chain. GerryChain gives you functions like
`recursive_tree_part` to generate such plans from scratch, but you may want to
use an actual districting plan from the real world instead. You also may want to
compare a real-life plan to your ensemble.

[`maup`](https://github.com/mggg/maup) is MGGG's package for doing common
spatial data operations with redistricting data. We'll use this package to
assign our basic geographic units to the districts in the plan we're interested
in. Our steps are:

-   Download a Shapefile of the districting plan we're interested in,
-   Use `maup` to assign the our basic units to the districts in that plan, and
    then
-   Create a GerryChain Partition using that assignment.

```python
>>> import maup
>>> import geopandas
>>> import matplotlib.pyplot as plt
```

## Downloading a plan

For this guide, we'll assign Massachusetts's 2020 block groups to the 2022
Massachusetts State Senate districting plan. We can use
[geopandas](https://geopandas.org) to download the shapefiles that we need straight from the
TIGER/Line files on the U.S. Census Bureau's website and load them into Python as GeoDataFrames:

```python
>>> districts = geopandas.read_file("https://www2.census.gov/geo/tiger/TIGER2022/SLDU/tl_2022_25_sldu.zip")
>>> units = geopandas.read_file("https://www2.census.gov/geo/tiger/TIGER2022/BG/tl_2022_25_bg.zip")
```

## Getting the assignment

Now we can use `maup` to assign our units to districts. See
[the `maup` documentation](https://github.com/mggg/maup/blob/master/README.md#assigning-precincts-to-districts)
for another example and more information.

First we'll load our units as a GeoDataFrame:

```python
>>> units = geopandas.read_file("zip://./BG25.zip")
```

Now we'll use `maup.assign` to get an assignment from units to districts:

```python
>>> assignment = maup.assign(units, districts)
```
Note that this produces a warning message something like the following:

```python
---------------------------------------------------------------------------


Geometry is in a geographic CRS. Results from 'area' are likely incorrect. Use 'GeoSeries.to_crs()' to re-project geometries to a projected CRS before this operation.

  df = df[df.area > area_cutoff].reset_index(drop=True)
UserWarning: Geometry is in a geographic CRS. Results from 'area' are likely incorrect. Use 'GeoSeries.to_crs()' to re-project geometries to a projected CRS before this operation.

  geometries = geometries[geometries.area > area_cutoff]
Geometry is in a geographic CRS. Results from 'area' are likely incorrect. Use 'GeoSeries.to_crs()' to re-project geometries to a projected CRS before this operation.

  return assign_to_max(intersections(sources, targets, area_cutoff=0).area)

```

This is because shapefiles from the Census Bureau all use a ``geographic" coordinate projection, using latitude/longitude coordinates to represent the locations of points.  These coordinates are too coarse for many geometric operations (e.g., accurate computations of lengths and areas), so it is recommended (but not required!) to convert to a "non-geographic" coordinate projection better suited for such computations.  One option is to reproject to a suitable UTM (Universal Transverse Mercator) projection via 

```python
>>> districts = districts.to_crs(districts.estimate_utm_crs())
>>> units = units.to_crs(units.estimate_utm_crs())
```

Now let's repeat the `maup.assign` command:

```python
>>> assignment = maup.assign(units, districts)
```

Now it runs without producing the warning message! 🎉 

Let's use the [pandas](http://pandas.pydata.org/) `.isna()` method to see if we
have any units that could not be assigned to districts:

```python
>>> assignment.isna().sum()
0
```

This means that every unit was successfully assigned. If our basic units were
too large to get a meaningful assignment, or if the districts did not cover all
of our units (e.g. if our units included parts of the Atlantic Ocean but the
districts did not), then we would have units with NA assignments that we would
need to make decisions about.  See [the `maup` documentation](https://github.com/mggg/maup/blob/master/README.md#prorating-data-when-units-do-not-nest-neatly)
for more information about how to handle such cases.

We'll save the assignment in a column of our `units` GeoDataFrame:

```python
>>> units["SENDIST"] = assignment
```

## Creating a `Partition` with the real-life assignment

Now we are ready to use this assignment in GerryChain. We'll start by loading in
our Graph from a pre-saved JSON file:

```python
>>> from gerrychain import Graph, Partition
>>> graph = Graph.from_json("./Block_Groups/BG25.json")
```

In order to get this assignment onto the graph, we need to match the nodes of
our graph to the geometries in `units` by their GEOIDs. We can use the `graph`
object's `.join()` method to do this matching automatically:

```python
>>> graph.join(units, columns=["SENDIST"], left_index="GEOID10", right_index="GEOID10")
```

The `left_index` and `right_index` arguments tell the `.join()` method to use
the `GEOID10` node attribute and the `GEOID10` column of `units` to match the
records in `units` to the nodes of our graph.

Now `graph` has a node attribute called `SENDIST` that we can use to create a
Partition:

```python
>>> real_life_plan = Partition(graph, "SENDIST")
```

To check our work, let's plot the `real_life_plan` using the Partition's
`.plot()` method:

```python
>>> real_life_plan.plot(units, figsize=(10, 10), cmap="tab20")
>>> plt.axis('off')
>>> plt.show()
```

![png](https://github.com/peterrrock2/Images_Outside_Repos/blob/main/output_23_0.png?raw=true)

That looks like a districting plan! Woohoo! 🎉🎉🎉

### Troubleshooting possible issues

If the plan looked like random noise or confetti, then we might suspect that
something had gone wrong. The two places we would want to look for problems
would be:

-   the `graph.join` call, which would go wrong if the GEOIDs did not match up
    correctly, or
-   the final `real_life_plan.plot` call, which would go wrong if the
    GeoDataFrame's index did not match the node IDs of our graph in the right
    way.

We could inspect both issues by making sure that the records with matching IDs
actually referred to the same block groups.

You also might run into problems when you go to run a Markov chain using the
partition we made. If the districts are not contiguous with respect to your
underlying graph, you would want to add edges (within reason) to make the graph
agree with the notion of contiguity that the real-life plan uses. See [What to
do about islands and connectivity](https://gerrychain.readthedocs.io/en/latest/user/islands.html)
for a guide to handling those types of issues.
