<h2>Veikkaus lotteries statistics visualizer</h2>

* fetch_results.py - downloads results for one of supported lotteries from veikkaus.fi
parameters:
    - -w [1-54] week number for which to download results
    - -y [2010-$curyear] year for which to download results
    - -g [lotto|ejackpot] game for which to download results

* gen_plot_source.py - generates input for gnuplot to create diagrams for results
    - -q be quiet

* anim.sh - calls gnuplot to render results as a graphs (.png), then merges them into animated .gif