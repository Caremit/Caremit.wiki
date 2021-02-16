A nice jupyternotebook demo about hwo to use and plot wfdb can be found here https://github.com/MIT-LCP/wfdb-python/blob/master/demo.ipynb

From there. we crystallized that the following seems the easiest way to get access to signals and annotations for both further processing and plotting.

Example from the notebook where we started
```python
# Demo 5 - Read a WFDB record and annotation. Plot all channels, and the annotation on top of channel 0.
import wfdb
record = wfdb.rdrecord('sample-data/100', sampto = 15000)
annotation = wfdb.rdann('sample-data/100', 'atr', sampto = 15000)

wfdb.plot_wfdb(record=record, annotation=annotation,
               title='Record 100 from MIT-BIH Arrhythmia Database',
               time_units='seconds')
```

it turns out that this [`plot_wfdb`](https://github.com/MIT-LCP/wfdb-python/blob/8269d411513d41370931d62abaf8bbc56053cc2a/wfdb/plot/plot.py#L632-L642) function uses an internal function to extract just everything needed, and then passes those to the more basic `wfdb.plot.plot.plot_signals()`.

```python
(signal, ann_samp, ann_sym, fs, ylabel, record_name, sig_units) = wfdb.plot.plot.get_wfdb_plot_items(record, annotation, True)
```
We even have detailed documentation about everything by looking into `wfdb.plot.plot.plot_items`

`ylabel` contains the names of the signals, `record_name` is used as title and just contains the filename, all others are best described in the documentation:
```
    signal : 1d or 2d numpy array, optional
        The uniformly sampled signal to be plotted. If signal.ndim is 1, it is
        assumed to be a one channel signal. If it is 2, axes 0 and 1, must
        represent time and channel number respectively.
    ann_samp: list, optional
        A list of annotation locations to plot, with each list item
        corresponding to a different channel. List items may be:
        - 1d numpy array, with values representing sample indices. Empty
          arrays are skipped.
        - list, with values representing sample indices. Empty lists
          are skipped.
        - None. For channels in which nothing is to be plotted.
        If `signal` is defined, the annotation locations will be overlaid on
        the signals, with the list index corresponding to the signal channel.
        The length of `annotation` does not have to match the number of
        channels of `signal`.
    ann_sym: list, optional
        A list of annotation symbols to plot, with each list item
        corresponding to a different channel. List items should be lists of
        strings. The symbols are plotted over the corresponding `ann_samp`
        index locations.
    fs : int, float, optional
        The sampling frequency of the signals and/or annotations. Used to
        calculate time intervals if `time_units` is not 'samples'. Also
        required for plotting ECG grids.
    ylabel : list, optional
        A list of strings specifying the final y labels. If this option is
        present, `sig_name` and `sig_units` will not be used for labels.
    sig_units : list, optional
        A list of strings specifying the units of each signal channel. Used
        with `sig_name` to form y labels, if `ylabel` is not set. This
        parameter is required for plotting ECG grids.
```