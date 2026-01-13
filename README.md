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

## Data Description

✏️ Training Data (train_data.csv)

A CSV file containing 700,000 rows x 28 columns.

Each row represents observations of a single subject at 100-millisecond intervals (1/10th of a second).

Column Information:
- fwd_pkt_count: Total packets in the forward direction
- bwd_pkt_count: Total packets in the backward direction
- fwd_tcp_pkt_count: TCP packets in the forward direction
- bwd_tcp_pkt_count: TCP packets in the backward direction
- fwd_udp_pkt_count: UDP packets in the forward direction
- bwd_udp_pkt_count: Number of UDP packets in the backward direction
- traffic_volume: Traffic size (bytes)
- peak_volume: When the current row's time is t, the maximum traffic_volume value occurring within the 1-second interval from t+1 to t+10

For meanings of other column items, refer to `t1_codebook.csv`.

🎯 Evaluation Data (test_inputs.pkl)

Input Data:
- 163,854 numpy arrays of size 100 × 27
- shape = (163854, 100, 27)
- 100 rows represent observations from t-99 to t in sequence
- Column structure is identical to training data (except peak_volume)
- Refer to test_set_columns.csv
- File path: “/aif/data/test_inputs.pkl”
Output Data (Labels):
- 163,854 × 1 numpy array
- The peak_volume value corresponding to the t-time point (= last row) for each sample in the input data = The maximum traffic_volume value from t+1 to t+10.

Input and output corresponds to as one set with matching indices.

Refer to the respective sample pkl files for the actual input and output data formats:

- `test_inputs_sample.pkl`
- `test_outputs_sample.pkl`

## Evaluation Metrics and Task 1 Ranking

$ \text{MAE} \frac{1}{n} \sum^n_{i=1} |x_i - x| $

Use basic MAE as the evaluation metric, but adjust the final ranking based on inference time.

By default, lower MAE on the leaderboard score yields a higher rank.
If MAE differences are close, and the MAE difference with the next rank(s) is within 0.1%, the faster inference speed is assigned a higher rank.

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