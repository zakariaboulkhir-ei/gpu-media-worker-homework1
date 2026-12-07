# Homework 1 — GPU Media Worker

A small, reproducible Sana image-generation run for DataTalksClub's Production AI Agents for Generative Media course.

## Run summary

- **Creative idea:** a storybook series about an imaginary botanical greenhouse floating above Paris.
- **Model:** Sana (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`)
- **Modality:** Image
- **Execution:** Nebius Serverless AI Endpoint
- **GPU:** L40S, region `eu-north1`
- **Assets:** 10 PNG images in `assets/`
- **Median generation latency:** 1.861 s
- **Recorded consumption:** $0.19 for this project run, based on the Nebius Billing → Payments entry
- **Projected cost at N=1000:** approximately $0.00057 per asset, estimated using the course's $0.75/hour L40S preemptible reference rate and treating the $0.19 consumption as this run's total cost. This is an estimate; use the live rate shown for the exact platform and region if recalculating.

The raw per-request timings and asset hashes are in [`assets/metrics.json`](assets/metrics.json). The first request took 5.774 s; the median across all ten requests is 1.861 s.

## Reproduce the run

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/).
2. From this repository folder, run:

   ```powershell
   uv sync --extra notebooks
   uv run jupyter lab
   ```

3. Open `homework.ipynb`. Follow the endpoint setup cells and enter your own Nebius Endpoint URL and token when prompted. They are saved locally in `.env`, which is ignored by Git. Never commit or share the token.
4. Skip the one-image demonstration request. Run the prompt/client setup cell, then the **Homework run: 10 assets** cell once. The outputs go under `runs/`.
5. Stop or delete the Endpoint immediately after the run to avoid ongoing charges.

## Cost method

With hourly GPU rate `P`, fixed startup/model-load time `F_s`, and median generation time `t_med`:

```text
r = P / 3600
projected USD per asset at N=1000 = (r × F_s) / 1000 + (r × t_med)
```

This project's estimate backs out the fixed portion from the $0.19 recorded total after subtracting the measured generation time for the ten requests. Billing may round usage, and the course reference rate may differ from the rate billed for a particular run.

## Homework answers

1. *I created a series of storybook illustrations of an imaginary botanical greenhouse floating above Paris. I chose this idea to explore how one place can be reimagined through different greenhouse layouts, plants, and lighting.*
2. Sana (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`)
3. Image
4. Endpoint
5. L40S
6. 1.861 seconds
7. Approximately $0.00057 USD per asset at N=1000 (estimate; assumptions above)

## Attribution

This homework adapts the Module 1 notebook and helper modules from [DataTalksClub's course repository](https://github.com/DataTalksClub/production-ai-agents-for-media-generation), distributed under the MIT License. Model and image endpoint are from Nebius' Sana Serverless template.
