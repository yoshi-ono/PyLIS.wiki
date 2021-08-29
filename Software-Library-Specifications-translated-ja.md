The library is implemented as a Python class library and its objectives
are as follows:
<br>このライブラリはPythonクラスライブラリとして実装されており、その目的は次のとおりです。

-   To provide a unified interface for multiple agent models.<br>複数のエージェントモデルに統一されたインターフェイスを提供します。

-   To specify joints with joint names and their positions/motions with numerical values normalized from -1 to +1, without knowledge of the IDs and the motion range for joints on the agent model.<br>エージェントモデルの関節のIDと動作範囲を知らなくても、関節名とその位置/動作を-1から+1まで正規化された数値で指定すること。

APIs are shown with *class.method* names. Items whose class name is Robot can be used for both HSR and R2D2.
<br>APIは* class.method *名で示されています。クラス名がRobotのアイテムは、HSRとR2D2の両方に使用できます。

## Source code<br>ソースコード

PyLIS/gym-foodhunting/gym\_foodhunting/foodhunting/gym\_foodhunting.py
<br>PyLIS / Gym-foodhunting / Gym \ _foodhunting / foodhunting / Gym \ _foodhunting.py

-   Robot Class<br>ロボットクラス

-   HSR Class<br>HSRクラス

-   R2D2 Class<br>R2D2クラス

## Locomotion<br>移動

Locomotion is implemented by rotating the left and right wheels with values between -1.0 and 1.0.
<br>移動は、-1.0〜1.0の値で左右の車輪を回転させることによって実装されます。

E.g., the robot moves forward by specifying 1.0 both to the left and right,  
turns left with -1.0 to the left & 1.0 to the right,  
and turns right with 1.0 to the left and -1.0 to the right.
<br>たとえば、ロボットは左右両方に1.0を指定して前進し、左に-1.0、右に1.0で左に曲がり、左に1.0、右に-1.0で右に曲がります。

-   API for setting wheel velocity<br>車輪速度を設定するためのAPI

    -   HSR.setWheelVelocity

    -   R2D2.setWheelVelocity

## Joint Control<br>共同制御

-   API for setting the velocity for a joint<br>ジョイントの速度を設定するためのAPI

    -   Robot.setJointVelocity

-   API for setting the position for a joint<br>ジョイントの位置を設定するためのAPI

    -   Robot.setJointPosition

-   API for setting the torque for a joint (not supported)<br>ジョイントのトルクを設定するためのAPI（サポートされていません）

    -   Robot. scaleJointForce<br>ロボット。 scaleJointForce

## Control APIs with Mnemonic<br>ニーモニックでAPIを制御する

-   HSR

    -   Setting the base roll position<br>ベースロール位置の設定

        -   HSR.setBaseRollPosition

    -   Setting the torso lift position<br>胴体リフト位置の設定

        -   HSR.setTorsoLiftPosition

    -   Setting the head position<br>頭の位置を設定する

        -   HSR.setHeadPosition

    -   Setting the arm position<br>腕の位置を設定する

        -   HSR.setArmPosition

    -   Setting the wrist position<br>手首の位置を設定する

        -   HSR.setWristPosition

    -   Setting the gripper position<br>グリッパー位置の設定

        -   HSR.setGripperPosition

-   R2D2

    -   Setting the head position<br>頭の位置を設定する

        -   R2D2.setHeadPosition

    -   Setting the gripper position<br>グリッパー位置の設定

        -   R2D2.setGripperPosition

## Sensors<br>センサー

-   Variables for color images and depth images from the wide angle camera on the head<br>頭部の広角カメラからのカラー画像と深度画像の変数

    -   Image arrays:<br>画像配列：

        -   RGB color image<br>RGBカラー画像

        -   Depth image<br>深度画像

        -   Segmentation mask buffer (not supported on PyLIS)<br>セグメンテーションマスクバッファ（PyLISではサポートされていません）

    -   Variables for image width and height<br>画像の幅と高さの変数

        -   Robot.CAMERA\_PIXEL\_WIDTH<br>Robot.CAMERA \ _PIXEL \ _WIDTH

        -   Robot.CAMERA\_PIXEL\_HEIGHT<br>Robot.CAMERA \ _PIXEL \ _HEIGHT

    -   API for camera images<br>カメラ画像のAPI

        -   Robot. getCameraImage<br>ロボット。 getCameraImage

-   APIs for getting sensory information<br>感覚情報を取得するためのAPI

    -   Camera input API<br>カメラ入力API

        -   Renders information obtained from Robot.getCameraImage (the camera input method) into tensors to be processed as observation in deep reinforcement learning.<br>Robot.getCameraImage（カメラ入力メソッド）から取得した情報をテンソルにレンダリングして、深層強化学習の観測として処理します。

        -   Robot.getObservation

    -   APIs for getting absolute position/direction<br>絶対位置/方向を取得するためのAPI
Acquires the absolute position and absolute direction of the robot.  
The absolute direction is returned in quaternion, which can be converted to the Euler form with the getEulerFromQuaternion PyBullet API.
<br>ロボットの絶対位置と絶対方向を取得します。絶対方向はクォータニオンで返されます。これは、getEulerFromQuaternion PyBulletAPIを使用してオイラー形式に変換できます。

        -   Robot.getPositionAndOrientation

    -   APIs for getting joint positions<br>共同ポジションを取得するためのAPI

        -   HSR

            -   Getting the base roll position<br>ベースロール位置の取得

                -   HSR.getBaseRollPosition

            -   Getting the torso lift position<br>胴体リフト位置の取得

                -   HSR.getTorsoLiftPosition

            -   Getting the head position<br>頭の位置を取得する

                -   HSR.getHeadPosition

            -   Getting the arm position<br>腕の位置を取得する

                -   HSR.getArmPosition

            -   Getting the wrist position<br>手首の位置を取得する

                -   HSR.getWristPosition

            -   Getting the gripper position<br>グリッパーの位置を取得する

                -   HSR.getGripperPosition

        -   R2D2

            -   Getting the head position<br>頭の位置を取得する

                -   R2D2.getHeadPosition

            -   Getting the gripper position<br>グリッパーの位置を取得する

                -   R2D2.getGripperPosition

    -   Collision detect APIs<br>衝突検出API
Determines whether the robot collides (contacts) with another object.
<br>ロボットが別のオブジェクトと衝突（接触）するかどうかを決定します。

        -   Robot.isContact

        -   HSR.isContact
