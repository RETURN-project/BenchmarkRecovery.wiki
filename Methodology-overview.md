1. Sample time series over non-disturbed forest areas
2. Preprocess sampled time series ([script optical](https://github.com/RETURN-project/Simulation/blob/master/Benchmarking/Prepare_opt_data.ipynb))
3. Characterize sampled time series (eg average seasonal pattern, model remainder and assess its standard deviation; [script optical](https://github.com/RETURN-project/Simulation/blob/master/Benchmarking/Char_opt_TS.ipynb))
4. Use time series characteristics to simulate new time series with known disturbance properties (timing, magnitude, recovery period [script](https://github.com/RETURN-project/Simulation/blob/master/Benchmarking/Simulate_TS.ipynb)).
5. Derive recovery indicators ([script](https://github.com/RETURN-project/Simulation/blob/master/Benchmarking/calc_recovery.ipynb))
6. Plot the performance of the recovery indicators ([script](https://github.com/RETURN-project/Simulation/blob/master/Benchmarking/Plot_performance_recovery.ipynb))