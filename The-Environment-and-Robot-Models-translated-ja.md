PyLIS \[15\], the 3D simulation environment, was implemented for
research in Human-Level Artificial Intelligence (HLAI) and Artificial
General Intelligence (AGI), based on the request for research "RFR: 3D
Agent Test Suite" \[4\] from the Whole Brain Architecture Initiative.
The software library reads a robot model into a virtual 3D space
equipped with a physics engine, acquires color and depth images from a
camera on the robot, and detects collisions. This chapter describes its
elements.
<br>3Dシミュレーション環境であるPyLIS \ [15 \]は、研究依頼「RFR：3D Agent Test Suite」に基づいて、人間レベルの人工知能（HLAI）と人工知能（AGI）の研究のために実装されました\ [4 \] Whole Brain ArchitectureInitiativeから。ソフトウェアライブラリは、ロボットモデルを物理エンジンを備えた仮想3D空間に読み込み、ロボットのカメラから色と深度の画像を取得し、衝突を検出します。この章では、その要素について説明します。

Physics Engine
<br>物理エンジン
--------------

PyLIS uses PyBullet as the physics engine \[1\]\[2\]\[3\]. PyBullet is a
software framework developed by the Bullet Physics team for applying the
laws of classical physics in a virtual 3D space, robot control, sensory
information acquisition, and collision detection. It can be easily used
with Python, a programming language used for many deep learning software
libraries such as Tensorflow \[12\] and PyTorch \[14\]. So, we chose
PyBullet, which is one of the most promising physics engines to be used
with deep learning frameworks \[4\].
<br>PyLISは、物理エンジン\ [1 \] \ [2 \] \ [3 \]としてPyBulletを使用します。 PyBulletは、仮想3D空間、ロボット制御、感覚情報の取得、および衝突検出に古典物理学の法則を適用するためにBulletPhysicsチームによって開発されたソフトウェアフレームワークです。 Tensorflow \ [12 \]やPyTorch \ [14 \]などの多くの深層学習ソフトウェアライブラリで使用されるプログラミング言語であるPythonで簡単に使用できます。そこで、ディープラーニングフレームワークで使用される最も有望な物理エンジンの1つであるPyBulletを選択しました\ [4 \]。

Robot Models
<br>ロボットモデル
------------

PyLIS supports the following robot models. Other models can be used if
they are described in URDF (the robot model format).
<br>PyLISは、次のロボットモデルをサポートしています。 URDF（ロボットモデル形式）で記述されている場合は、他のモデルを使用できます。

### Toyota HSR<br>トヨタHSR

HSR is a real robot created by Toyota Research Institute (TRI) and is
equipped with wheels, cameras, and an arm. As a model for simulating it
in virtual 3D space, URDF model files \[5\] and 3D mesh files \[6\] for
HSR are also provided by TRI. Fig. 1 shows a screenshot of the HSR model
loaded onto PyBullet.
<br>HSRは、豊田研究所（TRI）が開発したリアルロボットで、車輪、カメラ、アームを搭載しています。仮想3D空間でシミュレーションするためのモデルとして、HSR用のURDFモデルファイル\ [5 \]と3Dメッシュファイル\ [6 \]もTRIから提供されています。図1は、PyBulletにロードされたHSRモデルのスクリーンショットを示しています。

![PyLIS_Manual2019Fig2](https://user-images.githubusercontent.com/11871187/69934187-8ac64400-1514-11ea-8490-dbc9bf536073.png)

**Fig.2:** HSR model loaded into PyBullet
<br>**図2：** PyBulletにロードされたHSRモデル

The HSR URDF model provided by TRI has problems with PyBullet so that
the manipulator does not work and that the robot falls over due to
abnormal inertial force acting on the manipulator in some occasions. For
PyLIS, the manipulator of another robot model (R2D2) has been
transplanted to the HSR model.
<br>TRIが提供するHSRURDFモデルには、PyBulletに問題があり、マニピュレーターが機能せず、場合によってはマニピュレーターに異常な慣性力が作用してロボットが転倒することがあります。 PyLISの場合、別のロボットモデル（R2D2）のマニピュレーターがHSRモデルに移植されています。

### R2D2

R2D2 is a virtual robot model provided by PyBullet \[2\], which has
wheels, a camera, and an arm. PyBullet installation comes with its URDF
files.
<br>R2D2は、PyBullet \ [2 \]が提供する仮想ロボットモデルで、ホイール、カメラ、アームを備えています。 PyBulletのインストールには、URDFファイルが付属しています。

![PyLIS_Manual2019Fig3](https://user-images.githubusercontent.com/11871187/69934208-a5002200-1514-11ea-90d1-154491b18ca6.png)

**Fig.3:** R2D2 model loaded into PyBullet<br>**図3：** PyBulletにロードされたR2D2モデル
