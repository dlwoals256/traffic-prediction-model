# Intro

A model trained for network traffic prediction hackathon. problem and data provided by ETRI(Electronics and Telecommunications Research Institute), Korea, Republic of.

# Data

Data is not for public, so I cannot upload. But here's the description:

## Problem Description

🎓 Problem

Using data from up to 10 seconds prior, predict the maximum traffic_volume value within the next 10 intervals of 100 milliseconds each.

Input: Observed values up to a maximum of 100 past time points (t ~ t-99), where t is the current time point.

Output: The maximum traffic_volume value among the next 10 time points (t+1 ~ t+10) following t.

Predefined as a column named `peak_volume`.
The model input length can freely utilize values from 1 to 100. (e.g., using only 10 time points from t to t-9)
The training data (train_data.csv) is provided as a .csv file with only the `peak_volume` values pre-assigned, allowing participants to edit it to suit their desired training configuration.

The evaluation data (test_input_data.pkl) provides each sample's 100-point input values as a numpy array for convenient time-series processing in the inference environment after submission. (※ Excluding peak_volume)

You can specify any desired length within the maximum 100 points as the input length.

Example: To use only the last 10 time points including t, slice only the last 10 time points from each input sample → Indexing = [-10: , :]
Refer to the detailed data description section below and the provided test_inputs_sample.pkl and test_outputs_sample.pkl files.

# Experiment table

| **Experiment number** | **Hypothesis** | **Action** | **Leaderboard Score(High score: 2,000,000)** | **Lesson** |
| --- | --- | --- | --- | --- |
| #1 | Confirm that it's the time-series data and can use sliding window. | Transformer | 2,275,048.5 | Checking dataset integrity, not underfitted. |
| #2 | Feed Forward layer makes more stable to express non-linear characteristic. | Add fc_1 in front of fc_out | 2,261,000 | Got a new high score |
| #3 | Add data augmentation by dropout layer and stablity by Layer Normalization | Add nn.LayerNorm and nn.Dropout after positional encoding. | 2,391,047 | Score is decreased. |
| #4 | Attempt to change the main model to GRU. Refactor the format of dataset for convinince of developing. | Use nn.GRU | 2,438,369.5 | Score is decreased. |
| #5 | Attempt to MoE(Mixed of Expert). | One expert predicts calm, the other one predicts burst. Each model shares the gate model by Huber Loss. | 2,695,843.75 | Over engineered. Score is decreased. |
| #6 | MoE + Attention Pooling. | Add a module calculates Attention Score. | 3,893,175.75 | Score is decreased. Now it's clear the data is enough to use transformer. |
| #7 | Connect each Transformer encoder + (GRU + Attention Pooling) parallelly.| Combine Transformer encoder and GRU that I use. Give Attention Pooling to GRU to not loss information by slicing. | 2,177,969.75 | New high score. |
| #8 | Scale up | Increase of d_model, nhead | 2,433,163.25 | Score is decreased. |
| #9(final) | Define a derived variables. | To give the characteristic of gap between time steps, so it can capture the gap between burst calm. | 2,146,742.25 | New high score, the final score. |