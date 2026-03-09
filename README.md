# SkinTradeUpFinder

> **March 2023** — Built at age 17

A CS:GO skin trade-up calculator and optimizer. The idea was to find profitable trade-up contracts by computing expected value across skin float ranges, using GPU acceleration (OpenCL) for the combinatorial search space.

## What It Does

CS:GO trade-up contracts let you exchange 10 skins of one rarity for 1 skin of the next rarity tier. The output skin depends on the input floats and collections involved. This tool was meant to brute-force the search space to find trade-ups with positive expected value — essentially an arbitrage finder for the Steam marketplace.

## Tech Stack

- **C# / .NET 7** — Console application
- **OpenTK 4.7** — OpenGL/compute bindings
- **OpenCL.NET** — GPU-accelerated combinatorial search
- **Visual Studio 2022** (v17.4)

## Status

This was an early-stage project — the scaffolding and GPU compute dependencies are set up, but the core logic was never completed. Archived as-is.

## License

MIT License

Copyright (c) 2023

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
