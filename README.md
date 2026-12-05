# freight-rate-prediction
Predicts freight load prices with LightGBM, trained on 48,000 loads from Jan-Oct 2025. Fixes bad weights and drops the ~1.4% of loads with corrupted prices. Tested by time: median error 1.05% vs 3.07% for a simple benchmark. Leaves out market_index because it hurt accuracy in recent months.
