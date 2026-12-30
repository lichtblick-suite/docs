# Plot

The Plot Panel in Lichtblick is a user interface component designed to facilitate the visualization and control of plotting data. It allows to view, modify, and export graphical representations of datasets or modeling results.

![Plot panel](./images/plot-panel.png)

## Settings

### General

| Field                 | Descripiton                  |
| --------------------- | ---------------------------- |
| Sync with other plots | Sync timeline to other plots |

### Legend

| Field | Descripiton |
| --- | --- |
| Dislpay Legend | To display or hide the legend use the icon on the top left of the Plot |
| Position | Allows the user to select the position of the legend relative to the plot:<br/><ul><li>Floating</li><li>Left</li><li>Top</li><li>Hidden</li></ul> |
| Show Values | Shows the current y-axis value to the corresponding series in the legend |

![Plot panel labels](./images/plot-values-labels.png)

Plot series legend.

### Y Axis

| Field | Descripiton |
| --- | --- |
| Show labels | Option to select if the values are shown, or not, near the y-axis |
| Min | Minimum value for y-axis |
| Max | Maximum value for y-axis |

### X Axis

| Field | Descripiton |
| --- | --- |
| Default Value | Selects the default value for x-axis. Can also be defined individually for each series |
| Show labels | Option to select if the values are shown, or not, near the y-axis |
| Time window | For timestamp x-axis, selects how the visible time range is defined:<br/><ul><li>**Fixed:** shows the range set by Min and Max</li><li>**Sliding:** shows a window that moves with the playback time</li></ul> |
| Min | Minimum value for x-axis. Available with a Fixed time window or a non-timestamp x-axis |
| Max | Maximum value for x-axis. Available with a Fixed time window or a non-timestamp x-axis |
| Window size (s) | Sliding time window only. Duration, in seconds, of the data shown in the window. Defaults to 10 seconds |
| Playhead position | Sliding time window only. Position of the playback time in the window:<br/><ul><li>**Center:** shows the same amount of time before and after the playback time</li><li>**Right:** shows only the time leading up to the playback time</li></ul> |

Panning or zooming a plot with a sliding time window stops it from following the playback time. Use **Reset view** to follow it again.

### Series

| Field | Descripiton |
| --- | --- |
| Message path | Message path containing x-axis values for the series. Will override default x-axis values if set |
| Label | Label that can be given to the series |
| Color | Color used on the series |
| Line size | Width of line connecting data points |
| Show lines | Show lines connecting data points. Active by default |
| Timestamp | For time serie plots, selects the time information used for message ordening:<br/><ul><li>**Receive time:** is a time that refers to the when a message is received by `Lichtblick`, not when was originally published</li><li>**Header stamp:** is a `header.stamp` [ROS1](/connecting-to-data/frameworks/ros1.md) or [ROS2](/connecting-to-data/frameworks/ros2.md) field containing `sec` and `nsec` integers</li></ul> |

To remove a series from the Panel you use the `x`, next to each data series, like it's shown below.

![Plot panel series](./images/plot-panel-series.png)

To enter the data you want to plot, use [message path syntax](../message-path-syntax.md). Lichtblick suggests matching topics and fields as you type. Series paths also support [inline math operations and functions](../message-path-syntax.md#math-operations-and-expressions)—such as `/odom.twist.twist.linear.x * 3.6`, `sqrt(/vel.x ** 2 + /vel.y ** 2)`, `(/odom.pose.pose.position.x).derivative()`, or constant reference lines like `9.81`. Non-finite results (`NaN` and `±Infinity`) render as gaps in the plotted line.

You can also hover the plot to see the details in a tooltip. A vertical bar will appear, as well as a yellow marker on the playback timeline. If clicked the playback will jump to that point on the timeline.

## Download CSV data

With right click mouse button an option to download the plotted as `.csv` will appear.
