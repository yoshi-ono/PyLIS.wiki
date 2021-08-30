The simplest run
 <br>最も単純な実行
----------------

Operate the robot with the arrow keys without reinforcement learning.
 <br>強化学習なしで矢印キーを使用してロボットを操作します。
```python
import gym
import gym.spaces
import gym_foodhunting
import pybullet as p

def getAction():
    keys = p.getKeyboardEvents()
    if p.B3G_UP_ARROW in keys and keys[p.B3G_UP_ARROW] & p.KEY_IS_DOWN:
        return 0
    elif p.B3G_LEFT_ARROW in keys and keys[p.B3G_LEFT_ARROW] & p.KEY_IS_DOWN:
        return 1
    elif p.B3G_RIGHT_ARROW in keys and keys[p.B3G_RIGHT_ARROW] & p.KEY_IS_DOWN:
        return 2
    else:
        return 0

def main():
    env = gym.make('FoodHuntingDiscreteGUI-v0')
    # env = gym.make('FoodHuntingDiscrete-v0')
    print(env.observation_space, env.action_space)
    obs = env.reset()
    while True:
        action = getAction()
        # action = env.action_space.sample()
        obs, reward, done, info = env.step(action)
        # print(action, obs, reward, done, info)
        if done:
            obs = env.reset()
    env.close()

if __name__ == '__main__':
    main()
```
Simple reinforcement learning
 <br>簡単な強化学習
-----------------------------

PPO is used as the RN algorithm and CNN as the NN model.
 <br>PPOはRNアルゴリズムとして使用され、CNNはNNモデルとして使用されます。
```python
import argparse
import gym
import gym_foodhunting

from stable_baselines.common.policies import CnnPolicy
from stable_baselines.common.vec_env import DummyVecEnv
from stable_baselines import PPO2

def learn(env_name, save_file, total_timesteps):
    env = DummyVecEnv([lambda: gym.make(env_name)])
    model = PPO2(CnnPolicy, env, verbose=1)
    model.learn(total_timesteps=total_timesteps)
    model.save(save_file)
    del model
    env.close()

def play(env_name, load_file, total_timesteps):
    env = DummyVecEnv([lambda: gym.make(env_name)])
    model = PPO2.load(load_file, verbose=1)
    obs = env.reset()
    for i in range(total_timesteps):
        action, _states = model.predict(obs)
        obs, reward, done, info = env.step(action)
        # env.render() # dummy {env.render（）＃ダミー}
        if done:
            print(info)
    del model
    env.close()

if __name__ == '__main__':
    parser = argparse.ArgumentParser()
    parser.add_argument('--play', action='store_true', help='play or learn.')
    parser.add_argument('--env_name', type=str, default='FoodHuntingDiscreteGUI-v0', help='environment name.')
    parser.add_argument('--filename', type=str, default='saved_model', help='filename to save/load model.')
    parser.add_argument('--total_timesteps', type=int, default=10000, help='total timesteps.')
    args = parser.parse_args()
    if args.play:
        play(args.env_name, args.filename, args.total_timesteps)
    else:
        learn(args.env_name, args.filename, args.total_timesteps)
```
Learning:
 <br>学ぶ：
```
# Learn {学び}
python examples/example_rl.py --env_name="FoodHuntingDiscrete-v0" --total_timesteps=10000 --filename="saved_model"
```
Evaluation:
 <br>評価：
```
# Play without GUI {GUIなしでプレイ}
python examples/example_rl.py --env_name="FoodHuntingDiscrete-v0" --total_timesteps=10000 --filename="saved_model" --play

# Play with GUI {GUIで遊ぶ}
python examples/example_rl.py --env_name="FoodHuntingDiscreteGUI-v0" --total_timesteps=10000 --filename="saved_model" --play
```
More practical reinforcement learning
 <br>より実践的な強化学習
-------------------------------------

Multi-processing is used to simultaneously execute multiple environments
to reduce computation time (n\_cpu parameter). Monitoring during
calculation is performed and the model file is saved when the maximum
value of the average episode reward is updated. When the average episode
reward exceeds the specified threshold, learning is terminated
(reward\_threshold parameter).
 <br>マルチプロセッシングは、複数の環境を同時に実行して計算時間を短縮するために使用されます（n_cpuパラメーター）。平均エピソード報酬の最大値が更新されると、計算中の監視が実行され、モデルファイルが保存されます。平均エピソード報酬が指定されたしきい値を超えると、学習は終了します（reward_thresholdパラメーター）。

-   Source code <br>ソースコード

    -   PyLIS/gym-foodhunting/agents/ppo\_agent.py <br>PyLIS / Gym-foodhunting / agent / ppo_agent.py
```
cd gym-foodhunting

# Run this to enable SubprocVecEnv on Mac OS X. {これを実行して、Mac OSXでSubprocVecEnvを有効にします。}
# export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES {エクスポートOBJC_DISABLE_INITIALIZE_FORK_SAFETY = YES}
# see see https://github.com/rtomayko/shotgun/issues/69#issuecomment-338401331 {https://github.com/rtomayko/shotgun/issues/69#issuecomment-338401331を参照してください}

# See available options. {利用可能なオプションを参照してください。}

python agents/ppo_agent.py --help

# Learn {学び}
# This may take a few hours. {これには数時間かかる場合があります。}

time python agents/ppo_agent.py --env_name="FoodHuntingHSRDiscrete-v1" --total_timesteps=500000 --n_cpu=8 --reward_threshold=3.0 --tensorboard_log="tblog"
# Monitor {モニター}
tensorboard --logdir tblog

# Open web browser and access http://localhost:6006/ {Webブラウザーを開き、http：// localhost：6006 /にアクセスします。}
# Play with GUI {GUIで遊ぶ}
# This will open PyBullet window. {これにより、PyBulletウィンドウが開きます。}

time python agents/ppo_agent.py --env_name="FoodHuntingHSRDiscrete-v1" --load_file="FoodHuntingHSR-v1_best.pkl" --total_timesteps=500000 --n_cpu=8 --play
```