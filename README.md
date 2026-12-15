# Monte Carlo simulation for the Bear 100

Run simulations to calculate your odds of getting into the lottery. See my
[Hardrock](https://github.com/bdlangton/monte-carlo-for-hardrock),
[Western States](https://github.com/bdlangton/monte-carlo-for-western-states),
[High Lonesome](https://github.com/bdlangton/monte-carlo-for-high-lonesome) and
[Crazy Mtn](https://github.com/bdlangton/monte-carlo-for-crazy-mtn) simulations.

Note that there could be differences between these results and what Bear
publishes. It depends on how many simulation runs you do, but also it
depends on if the total number of selections changes and whether the preliminary
ticket numbers end up changing.

## Running simulations

You can run simulations by invoking `main.rb` and it'll prompt you for how many
simulations to run and whether to include the chance of landing on the waitlist
in the odds.

```ruby
ruby main.rb
```

To skip the prompts you can provide some or all of the parameters: year,
simulations, and waitlist (y/n).

```ruby
ruby main.rb 2027 1000 y
```

You could also start up `irb` and run it that way:

```ruby
load 'monte_carlo.rb'
mc = MonteCarlo.new(<year>, <num-of-simulations>, <include-waitlist-boolean>)
mc.run_simulations
mc.calculate_odds
```

## Entrants

Entrant counts are hardcoded in JSON files in the `years` folder, so make sure
those are updated before running simulations.
