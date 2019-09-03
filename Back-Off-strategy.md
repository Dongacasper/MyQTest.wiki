The backoff strategy was done using "strategy pattern" mixed with a "chain of responsibility pattern"

StrategyContext decides what strategy should be triggered, and when it fails it will call the next strategy.

StrategyInterface is an interface for all current and future strategies.

each strategy implements the StrategyInterface and has its own backoff strategy,