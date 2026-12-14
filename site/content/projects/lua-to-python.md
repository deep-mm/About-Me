+++
author = "Deep Mehta"
title = "Lua to Python Data Analysis Toolkit"
date = "2022-10-11"
description = "A team project that ports a Lua data analysis tool to a tested Python package."
tags = ["python", "data-analysis"]
+++

We ported a Lua data analysis tool into a Python package for exploring CSV data. The package treats numeric and categorical columns differently: it reports a median and a measure of spread for numbers, and uses the most common value and entropy to summarize categories.

The repository includes sample data, a command-line test runner, and unit tests. A GitHub Actions workflow generates the package documentation from the code.

**Repository:** [Lua to Python](https://github.com/deep-mm/SE-LUA-To-Python)
