"files.zip" contains the python code + figures from report
"files extension.zip" contains figures from extension found on report

Grid-Scale Battery Energy Arbitrage

Coursework for the Energy Generation and Storage module at King's College London (2026).

This project uses linear programming in Python to decide when a 2 MWh grid-scale battery should charge and discharge, buying electricity when it's cheap and selling when it's expensive. The model runs over 60 days of hourly UK day-ahead prices, solving one 24-hour optimisation per day and carrying the battery's charge level over to the next.

Over the 60 days it made £13,372 in arbitrage profit with zero constraint violations, confirmed by four automated checks built into the pipeline: units, power limits, energy balance and charge limits.

I also extended the model to put a price on the carbon emitted while charging. A small penalty of about £15/tCO₂ cut charging emissions by 20–25% while costing less than 3% of profit.

Built with: Python, pandas, SciPy (HiGHS solver), Matplotlib
