RESEARCH RULES  (RESEARCH.md, read before every research run)

MARKETS      [US ETFs and large US stocks]
DATA         free daily data only: yfinance, Ken French library, FRED, Cboe
LOCKED       the last 24 months are locked. Build and tune on everything
             before them. Open the locked months once, at the very end
COSTS        5 bps fees + 5 bps slippage per side on every trade.
             Every result is reported after costs
PASS BAR     t-stat of the mean monthly return above 2.0 on full history
             positive after costs on the locked months
             still positive with costs doubled
             the 4 nearest settings keep at least half of the Sharpe
HONESTY      never type a price, a return or a result from memory.
             Every number comes from a file your own code wrote
JOURNAL      every run appends its log to journal/research_log.md
VERDICT      every run ends with one line:
             STRATEGY | SURVIVES or DIES | SHARPE ALL / LOCKED | MAX DD |
             T-STAT | WHAT HELD or WHAT KILLED IT | NEXT TEST
HANDOFF      end every run on a new branch research/<strategy>-<date>.
             Commit research/ and journal/, push it and open a pull
             request titled with the verdict line. Never merge it
FILES        work only in research/, journal/, orders/ and broker/.
             Copy a strategy into research/ before you change it and
             never edit strategies/, bots/ or skills/. For research runs
             these file rules replace the ones in AGENTS.md
LIMITS       research and paper trading only. No live order ever
             leaves this folder without my written GO LIVE
ESCALATION   stop and ask me only for a missing data source or a rule
             you cannot follow. Everything else, decide within the rules
