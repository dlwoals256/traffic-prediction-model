# traffic-prediction-model
A model trained for network traffic prediction hackathon. problem and data provided by ETRI(Electronics and Telecommunications Research Institute), Korea, Republic of.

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