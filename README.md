# Reinforcement Learning Project Report (README)

## 1. Group Details

-   **Group Members:** Pranshul Sharma, Mahesh Katyayan, Satyam Rathor,
    Aditya Roshan\
-   **Roll Numbers:** 22bec033, 22bec023, 22bec042, 22bec003\
-   **Group Size:** 4

------------------------------------------------------------------------

## 2. Problem Statement

This project focuses on training an **RL agent using PPO** to play the
**Atari game: KungFuMaster-v5**.\
The goal is to optimize the agent's movement and decision-making such
that it learns to survive longer, defeat enemies efficiently, and
maximize total reward.

------------------------------------------------------------------------

## 3. Environment and Dataset

-   **Environment:** ALE/KungFuMaster-v5\
-   **Wrapper Used:** AtariWrapper (terminal_on_life_loss=True)\
-   **Observation:** 84×84 grayscale frames\
-   **Action Space:** Discrete

------------------------------------------------------------------------

## 4. RL Algorithm Used --- PPO

-   **Policy:** CnnPolicy\
-   **Framework:** Stable-Baselines3\
-   **Benefits:** Stable updates, GPU efficiency, strong Atari
    performance

------------------------------------------------------------------------

## 5. Training Setup

-   **Timesteps:** 1,000,000\
-   **Algorithm:** PPO\
-   **Device:** CUDA GPU\
-   **Wrappers:** Monitor, DummyVecEnv, VecTransposeImage

------------------------------------------------------------------------

## 6. Training Progress (Screenshots)

### **Training Output**

[Click to view Training
Output](https://drive.google.com/uc?export=view&id=1_eUEcEteTT9VsSS0Tkq3K6Ybm3fYzw7s)

### **Testing Output**

[Click to view Testing
Output](https://drive.google.com/uc?export=view&id=1DJ4CdwWb2ONJGmtnMvVGrvPWw8cdHMno)

### **Gameplay Frame Preview**

[Click to view Gameplay
Frame](https://drive.google.com/uc?export=view&id=1NqUNxjV-rR_n-3xIMqmnS1tG7L4sFbuq)

### **Video Recording Logs**

[Click to view Video
Logs](https://drive.google.com/uc?export=view&id=1L8SnR4XilnQsx_wbDYS4RlYGP7mzHdbP)

------------------------------------------------------------------------

## 7. Model Saving

    kungfumaster_ppo_model.zip

------------------------------------------------------------------------

## 8. Testing the Agent

-   **Episodes:** 100\
-   **Metrics:** Reward, steps\
-   **Environment:** Fresh instance

------------------------------------------------------------------------

## 9. Gameplay Videos

-   **10 videos recorded**\
-   Saved in: `videos/`

------------------------------------------------------------------------

## 10. Steps to Reproduce

### **Install**

``` bash
pip install gymnasium stable-baselines3[extra] ale-py
```

### **Train**

Run your PPO training script.

### **Save / Load**

``` python
model.save("kungfumaster_ppo_model")
model = PPO.load("kungfumaster_ppo_model")
```

### **Evaluate & Record Videos**

Use evaluation loop with `RecordVideo`.

------------------------------------------------------------------------

## 11. Conclusion

-   PPO trains successfully on a single GPU.\
-   Agent reward improves steadily over time.\
-   Gameplay videos confirm effective learned behavior.

------------------------------------------------------------------------

## 12. References

-   Stable-Baselines3\
-   Gymnasium\
-   ALE\
-   PPO (Schulman et al.)
