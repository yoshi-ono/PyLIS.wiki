This part describes a sample environment with a sample agent to perform
deep reinforcement learning.  
The terms "environment", "agent", "observation,"
"action," "reward" are used as those in the field of reinforcement
learning.
<br>このパートでは、深層強化学習を実行するためのサンプルエージェントを使用したサンプル環境について説明します。 「環境」、「エージェント」、「観察」、「行動」、「報酬」という用語は、強化学習の分野で使用されます。

Sample Environment
<br>サンプル環境
------------------

### Source code<br>ソースコード

-   PyLIS/gym-foodhunting/gym\_foodhunting/foodhunting/gym\_foodhunting.py<br>PyLIS / Gym-foodhunting / Gym \ _foodhunting / foodhunting / Gym \ _foodhunting.py

    -   FoodHuntingEnv Class<br>FoodHuntingEnvクラス

### Robot model<br>ロボットモデル

-   HSR is used.<br>HSRが使用されます。

-   Only the left and right wheels are controlled.<br>左右の車輪だけが制御されます。

-   The robot models can be specified with the following setting file parameter:<br>ロボットモデルは、次の設定ファイルパラメータで指定できます。

    -   PyLIS/gym-foodhunting/gym\_foodhunting/\_\_init\_\_.py<br>PyLIS / Gym-foodhunting / Gym \ _foodhunting / \ _ \ _ init \ _ \ _。py

    -   Robot models are specified with the robot\_model parameter.<br>ロボットモデルは、robot \ _modelパラメーターで指定されます。

-   Implemented classes<br>実装されたクラス

    -   HSR (Learning with its wheels and all its joints can be controlled with continuous values<br>HSR（ホイールとすべてのジョイントを使用した学習は連続値で制御できます
 requires much more time than the two other classes below.)
<br> 以下の他の2つのクラスよりもはるかに多くの時間が必要です。）

    -   HSRSimple (continuous action values for only wheels)<br>HSRSimple（ホイールのみの連続アクション値）

    -   HSRDiscrete (discrete action values for only wheels)<br>HSRDiscrete（ホイールのみの離散アクション値）

### Task setting<br>タスク設定

-   Environment compatible to OpenAI Gym \[7\]\[8\]<br>OpenAIジムと互換性のある環境\ [7 \] \ [8 \]

    -   The OpenAI Gym compatible environment makes the use of existing deep reinforcement learning libraries easier. (See below.)<br>OpenAI Gymと互換性のある環境により、既存の深層強化学習ライブラリを簡単に使用できます。 （下記参照。）

-   Procedure<br>手順

    -   Place one robot and one or more baits in a virtual 3D space randomly.<br>1台のロボットと1つ以上の餌を仮想3D空間にランダムに配置します。

        -   Reset API<br>APIをリセット

            -   FoodHuntingEnv.reset

            -   FoodHuntingEnv.\_generateFoodPositions<br>FoodHuntingEnv。\ _ generateFoodPositions

    -   When the robot touches a bait, it earns reward 1 and the bait disappears.<br>ロボットが餌に触れると、報酬1を獲得し、餌が消えます。

        -   Step APIs<br>ステップAPI

            -   FoodHuntingEnv.step

            -   FoodHuntingEnv.\_getReward<br>FoodHuntingEnv。\ _ getReward

            -   HSRSimple.setAction

            -   HSRDiscrete.setAction

    -   When a certain number of steps elapse or all the baits are consumed, the episode is terminated.<br>一定の歩数が経過するか、すべての餌が消費されると、エピソードは終了します。

        -   Step API<br>ステップAPI

            -   FoodHuntingEnv.step

-   Difficulty of the task<br>タスクの難しさ

    -   Parameters can be set in the setting file:<br>パラメータは設定ファイルで設定できます：

        -   PyLIS/gym-foodhunting/gym\_foodhunting/\_\_init\_\_.py<br>PyLIS / Gym-foodhunting / Gym \ _foodhunting / \ _ \ _ init \ _ \ _。py

    -   Number of baits (num\_foods)<br>餌の数（num \ _foods）

        -   Number of baits with positive reward +1.<br>正の報酬が+1された餌の数。
If there are many baits, the agent must prioritize them in order to have a better result.
<br>多くの餌がある場合、エージェントはより良い結果を得るためにそれらを優先する必要があります。

    -   Number of fake baits (num\_fakes)<br>偽の餌の数（num \ _fakes）

        -   Number of baits with negative reward -1.<br>負の報酬を持つ餌の数-1。
The agent must seek baits while avoiding fake baits.
<br>エージェントは、偽の餌を避けながら餌を探す必要があります。

    -   The size of baits (object\_size)<br>餌のサイズ（object \ _size）

        -   The larger they are, the easier the task is.<br>それらが大きいほど、タスクは簡単になります。

    -   Range of random bait distribution<br>ランダムベイト分布の範囲

        -   Radius (object\_radius\_scale)<br>半径（object \ _radius \ _scale）

        -   Offset (object\_radius\_offset)<br>オフセット（object \ _radius \ _offset）

        -   Angle (object\_angle\_scale)<br>角度（object \ _angle \ _scale）

        -   The smaller the range is, the easier the task is.<br>範囲が小さいほど、作業が簡単になります。

    -   Max steps per episode (max\_steps)<br>エピソードあたりの最大ステップ数（max \ _steps）

        -   The episode is reset when steps reaches the max step number.<br>ステップが最大ステップ数に達すると、エピソードはリセットされます。

### Observation<br>観察

-   Based on the input from the camera, the observation is rendered as tensor by integrating the color image (RGB 3D) and depth image (1D) for each pixel.<br>カメラからの入力に基づいて、各ピクセルのカラー画像（RGB 3D）と深度画像（1D）を統合することにより、観測がテンソルとしてレンダリングされます。

    -   Tensor of width×height×4<br>幅×高さ×4のテンソル

-   Color image and depth image<br>カラー画像と深度画像

    -   Step APIs<br>ステップAPI

        -   FoodHuntingEnv.step

        -   Robot. getObservation<br>ロボット。 getObservation

-   Absolute position and absolute direction<br>絶対位置と絶対方向

    -   Absolute position is a 3D data, absolute direction is a quaternion.<br>絶対位置は3Dデータであり、絶対方向はクォータニオンです。

    -   Step APIs<br>ステップAPI

        -   FoodHuntingEnv.step

        -   Robot.getPositionAndOrientation

### Actions<br>行動

-   Locomotion by robot wheels<br>ロボットの車輪による移動

    -   Either "discrete" or "continuous" can be specified for values in the setting file:<br>設定ファイルの値には、「離散」または「連続」のいずれかを指定できます。

        -   PyLIS/gym-foodhunting/gym\_foodhunting/\_\_init\_\_.py<br>PyLIS / Gym-foodhunting / Gym \ _foodhunting / \ _ \ _ init \ _ \ _。py

        -   For the robot\_model parameter, HSRDiscrete is for discrete and HSRSimple is for continuous values.<br>robot \ _modelパラメーターの場合、HSRDiscreteは離散値用で、HSRSimpleは連続値用です。

    -   If discrete:<br>離散の場合：

        -   Actions are:<br>アクションは次のとおりです。

            -   Go forward<br>前進する

            -   Turn right<br>右に曲がる

            -   Turn left<br>左折してください

        -   HSRDiscrete.setAction

    -   If continuous:<br>継続的な場合：

        -   Actions are:<br>アクションは次のとおりです。

            -   The velocity of the right wheel<br>右輪の速度

            -   The velocity of the left wheel<br>左輪の速度

        -   HSRSimple.setAction

-   Step API<br>ステップAPI

    -   FoodHuntingEnv.step

### Rewards<br>報酬

When the robot touches a bait, it gets a positive reward +1.  
The number of the baits are the max total reward of the episode.  
For every time step, the agent gets a small negative reward: -1×(number of baits)/(max step number)  
E.g., if the number of baits is 10 and max step number is 200, the agent gets the reward of -1×10/200=-0.05 per step.    
To maximize the total reward, the agent must touch all the baits as soon as possible.
<br>ロボットが餌に触れると、正の報酬+1が得られます。餌の数は、エピソードの最大合計報酬です。タイムステップごとに、エージェントは小さな負の報酬を受け取ります：-1×（餌の数）/（最大ステップ数）たとえば、餌の数が10で、最大ステップ数が200の場合、エージェントは-の報酬を受け取ります。 1×10/200 =-ステップあたり0.05。合計報酬を最大化するには、エージェントはできるだけ早くすべての餌に触れる必要があります。

-   Step APIs<br>ステップAPI

    -   FoodHuntingEnv.step

    -   FoodHuntingEnv. \_getReward<br>FoodHuntingEnv。 \ _getReward

### Rendering<br>レンダリング

-   With or without rendering can be selected in the setting file:<br>レンダリングの有無は、設定ファイルで選択できます。

    -   gi\_3d\_sim\_env/gym-foodhunting/gym\_foodhunting/\_\_init\_\_.py<br>gi \ _3d \ _sim \ _env / gym-foodhunting / Gym \ _foodhunting / \ _ \ _ init \ _ \ _。py

-   Environments of which the id parameter contains the string GUI in the setting file are rendered, otherwise not rendered.<br>idパラメーターに設定ファイルの文字列GUIが含まれている環境がレンダリングされ、それ以外の場合はレンダリングされません。
For example, FoodHuntingHSR-v0 is without rendering and FoodHuntingHSRGUI-v0 is with rendering.
<br>たとえば、FoodHuntingHSR-v0はレンダリングなしで、FoodHuntingHSRGUI-v0はレンダリングありです。

-   Environments without rendering enable fast learning.<br>レンダリングのない環境では、高速な学習が可能になります。

-   When evaluating a learned model, use an environment with rendering to visually check the behavior of the robot.<br>学習したモデルを評価するときは、レンダリングのある環境を使用して、ロボットの動作を視覚的に確認します。

![PyLIS_Manual2019Fig4](https://user-images.githubusercontent.com/11871187/69937720-d2ea6400-151e-11ea-8f93-03af808988e9.png)

**Fig. 3:** Running model evaluation with rendering. The robot (center)
is HSR, red spheres are true baits, red cubes are fake baits, the upper
left window is the RGB image from the camera position, left middle
window is the depth image, lower left window is the segmentation mask
buffer (not used in PyLIS).
<br>**図。 3：**レンダリングを使用したモデル評価の実行。ロボット（中央）はHSR、赤い球は真の餌、赤い立方体は偽の餌、左上のウィンドウはカメラ位置からのRGB画像、左中央のウィンドウは深度画像、左下のウィンドウはセグメンテーションマスクバッファーです（ PyLISでは使用されません）。

Sample agent
<br>サンプルエージェント
------------

### Deep reinforcement learning library<br>深層強化学習ライブラリ

Deep reinforcement learning was implemented using Stable Baselines \[9\]
\[10\], one of the reinforcement learning libraries. Stable Baselines is
an implementation of the reinforcement learning algorithm developed by
Hill, Ashley, and others, with many improvements based on the OpenAI
Baselines implementation \[9\].
<br>深層強化学習は、強化学習ライブラリの1つであるStable Baselines \ [9 \] \ [10 \]を使用して実装されました。 Stable Baselinesは、Hill、Ashleyなどによって開発された強化学習アルゴリズムの実装であり、OpenAIBaselinesの実装\ [9 \]に基づいて多くの改良が加えられています。

Stable Baselines uses Tensorflow \[12\] internally, and the use of GPU
can significantly reduce the computation time. In this environment,
however, the calculation load of physics engine (PyBullet) for CPU is
larger than that of deep reinforcement learning and the effect of GPU is
limited.
<br>安定したベースラインは内部でTensorflow \ [12 \]を使用し、GPUを使用すると計算時間を大幅に短縮できます。ただし、この環境では、CPUの物理エンジン（PyBullet）の計算負荷が深層強化学習の計算負荷よりも大きく、GPUの効果が制限されます。

### Reinforcement learning algorithms<br>強化学習アルゴリズム

PPO \[11\] is used as reinforcement learning algorithm. PPO is currently
one of the most powerful reinforcement learning algorithms, which
supports continuous/discrete action, recurrent models, and
multi-processing \[9\]. It is also possible to replace it with other
reinforcement learning methods such as A2C supported by Stable Baselines
\[9\].
<br>PPO \ [11 \]は、強化学習アルゴリズムとして使用されます。 PPOは現在、最も強力な強化学習アルゴリズムの1つであり、連続/離散アクション、反復モデル、およびマルチプロセッシング\ [9 \]をサポートしています。安定ベースライン\ [9 \]でサポートされているA2Cなどの他の強化学習方法に置き換えることもできます。

### Source code<br>ソースコード

-   PyLIS/gym-foodhunting/agents/ppo\_agent.py<br>PyLIS / Gym-foodhunting / agent / ppo \ _agent.py

### Neural network model<br>ニューラルネットワークモデル

CNN+LSTM is used as neural network model.
<br>CNN + LSTMはニューラルネットワークモデルとして使用されます。

-   Policy class<br>ポリシークラス

    -   stable\_baselines.common.policies.CnnLstmPolicy<br>安定した\ _baselines.common.policies.CnnLstmPolicy

It is also possible to replace it with a normal CNN model (CnnPolicy) or
MLP model (MlpPolicy).
<br>通常のCNNモデル（CnnPolicy）またはMLPモデル（MlpPolicy）に置き換えることもできます。

### Learning on the neural network model<br>ニューラルネットワークモデルでの学習

-   The following parameters can be specified for learning.<br>学習用に以下のパラメータを指定できます。

    -   Environment name (env\_name)<br>環境名（env \ _name）

        -   E.g.: FoodHuntingHSR-v0<br>例：FoodHuntingHSR-v0

    -   Load file name (load\_file)<br>ファイル名をロードします（load \ _file）

        -   Initial values for the weights of the neural network model are set from the file.<br>ニューラルネットワークモデルの重みの初期値は、ファイルから設定されます。

    -   Save file name (save\_file)<br>ファイル名を保存します（save \ _file）

        -   The weights of the neural network model learning are saved to the file.<br>ニューラルネットワークモデル学習の重みはファイルに保存されます。

    -   Tensorboard log file name (tensorboard\_log)<br>Tensorboardログファイル名（tensorboard \ _log）

        -   Save log data from Tensorflow \[12\] used inside Stable Baselines to the file. The log file is also used to monitor the progress of learning on Tensorboard \[13\] (see below).<br>StableBaselines内で使用されるTensorflow \ [12 \]からのログデータをファイルに保存します。ログファイルは、Tensorboard \ [13 \]での学習の進行状況を監視するためにも使用されます（以下を参照）。

    -   Total time steps (total\_timesteps)<br>合計時間ステップ（total \ _timesteps）

        -   Learning is terminated when the number of steps elapse.<br>ステップ数が経過すると、学習は終了します。

    -   Number of CPU cores (n\_cpu)<br>CPUコアの数（n \ _cpu）

        -   Run multiple environments simultaneously with multi-processing.<br>マルチプロセッシングと同時に複数の環境を実行します。

        -   Specifying twice the actual number of cores often provides optimal performance.<br>多くの場合、実際のコア数の2倍を指定すると、最適なパフォーマンスが得られます。

    -   Reward threshold (reward\_threshold)<br>報酬のしきい値（reward \ _threshold）

        -   Learning is terminated when total reward exceeds this threshold.<br>合計報酬がこのしきい値を超えると、学習は終了します。

    -   Learning API<br>学習API

        -   ppo\_agent.learn<br>ppo \ _agent.learn

    -   Visualizing learning log data on Tensorboard<br>Tensorboardで学習ログデータを視覚化する

        -   The log data for learning is saved in the directory specified by the Tensorboardlog file name ("FoodHuntingLog" in the following example).<br>学習用のログデータは、Tensorboardlogファイル名（次の例では「FoodHuntingLog」）で指定されたディレクトリに保存されます。

        -   To start the Tensorboard server, execute the following command:<br>Tensorboardサーバーを起動するには、次のコマンドを実行します。

            -   `tensorboard \--logdir "FoodHuntingLog"`<br>`tensorboard \ -logdir" FoodHuntingLog "`

        -   Next, start a web browser and access http://localhost:6006/ to display Tensorboard. Fig. 4 shows how Tensorboard is displayed on the web browser, where camera images and parameter sequences are visualized.<br>次に、Webブラウザーを起動し、http：// localhost：6006 /にアクセスしてTensorboardを表示します。図4は、カメラ画像とパラメータシーケンスが視覚化されたWebブラウザにTensorboardがどのように表示されるかを示しています。

![PyLIS_Manual2019Fig5](https://user-images.githubusercontent.com/11871187/69937747-e8f82480-151e-11ea-921a-ae22ae0d4a4b.png)

**Fig.4**: Tensorboard on a Web browser
<br>**図4 **：Webブラウザ上のテンソルボード

### Neural network model evaluation<br>ニューラルネットワークモデルの評価

-   The following parameters can be specified for evaluation:<br>評価用に次のパラメータを指定できます。

    -   Environment name (env\_name)<br>環境名（env \ _name）

        -   E.g.: FoodHuntingHSR-v0<br>例：FoodHuntingHSR-v0

    -   Load filename (load\_file)<br>ファイル名をロードします（load \ _file）

        -   Initial values for the weights of the neural network model are set from the file.<br>ニューラルネットワークモデルの重みの初期値は、ファイルから設定されます。

    -   Total time steps (total\_timesteps)<br>合計時間ステップ（total \ _timesteps）

        -   Evaluation is terminated when the number of steps elapse.<br>ステップ数が経過すると評価は終了します。

    -   Number of CPU cores (n\_cpu)<br>CPUコアの数（n \ _cpu）

        -   Run multiple environments simultaneously with multi-processing.<br>マルチプロセッシングと同時に複数の環境を実行します。

        -   Specifying twice the actual number of cores often provides optimal performance.<br>多くの場合、実際のコア数の2倍を指定すると、最適なパフォーマンスが得られます。

        -   When rendering is present, the number of windows displayed is limited to one to reduce the load.<br>レンダリングが存在する場合、負荷を軽減するために、表示されるウィンドウの数は1つに制限されます。
When there is no rendering, it is as specified by n\_cpu.
<br>レンダリングがない場合は、n \ _cpuで指定されたとおりです。

-   evaluationAPI<br>EvaluationAPI

    -   ppo\_agent.play<br>ppo \ _agent.play
