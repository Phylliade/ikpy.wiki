<mujoco model="robot">
  <compiler angle="radian" meshdir="robot_assets/"/>
  <option impratio="10" timestep="0.001" iterations="100" tolerance="1e-10"/>
  <default>
    <default class="robot">
      <material specular="0.5" shininess="0.25"/>
      <joint armature="0.1" damping="1" axis="0 0 1" range="-2.8973 2.8973"/>
      <general dyntype="none" biastype="affine" ctrlrange="-2.8973 2.8973" forcerange="-87 87"/>

      <!-- 可视化类别定义 -->
      <default class="robot/visual">
        <geom type="mesh" contype="0" conaffinity="0" group="2" solref=".01 1" solimp=".99 .99 .01"/>
      </default>
      <!-- 检测碰撞类别定义 -->
      <default class="robot/collision">
        <geom type="mesh" group="3" solref=".01 1" solimp=".99 .99 .01"/>
      </default>
      <default class="gripper">
        <joint axis="0 0 1" type="slide" range="0 0.044"/>
      </default>
      <site size="0.001" rgba="0.5 0.5 0.5 0.3" group="4"/>
    </default>
  </default>


  <asset>
    <!-- 材料颜色定义 -->
    <material class="robot" name="off_white" rgba="0.901961 0.921569 0.929412 1"/>
    <material class="robot" name="dark_grey" rgba="0.25 0.25 0.25 1"/>
    <material class="robot" name="light_green" rgba="0.722 0.953 0.086 1"/>

    <!--  meshes -->
    <mesh name="link0_1" file="link0_1.stl"/>
    <mesh name="link0_2" file="link0_2.stl"/>
    <mesh name="link1_1" file="link1_1.stl"/>
    <mesh name="link1_2" file="link1_2.stl"/>
    <mesh name="link2" file="link2.stl"/>
    <mesh name="link3_1" file="link3_1.stl"/>
    <mesh name="link3_2" file="link3_2.stl"/>
    <mesh name="link3_3" file="link3_3.stl"/>
    <mesh name="link4" file="link4.stl"/>
    <mesh name="hand" file="hand.stl"/>
    <mesh name="gripper_left" file="gripper_left.stl"/>
    <mesh name="gripper_left_front" file="gripper_left_front.stl"/>
    <mesh name="gripper_left_back" file="gripper_left_back.stl"/>
    <mesh name="gripper_left_top" file="gripper_left_top.stl"/>
    <mesh name="gripper_right" file="gripper_right.stl"/>
    <mesh name="gripper_right_front" file="gripper_right_front.stl"/>
    <mesh name="gripper_right_back" file="gripper_right_back.stl"/>
    <mesh name="gripper_right_top" file="gripper_right_top.stl"/>
  </asset>

  <worldbody>
    <light name="top" pos="0 0 2" mode="trackcom"/>
    <!-- link0部分 -->
    <body name="base_link" childclass="robot">
      <inertial mass="38" pos="-0.0633 0.067348 0.56301" fullinertia="0.18657  0.41169 0.32653 -0.0095997 -6.3158E-06 -8.7912E-06"/>
      <!-- link0可视化部分 -->
      <geom mesh="link0_1" material="dark_grey" class="robot/visual"/>
      <geom mesh="link0_2" material="light_green" class="robot/visual"/>
      <!-- link0检测碰撞部分 -->
      <geom mesh="link0_1" class="robot/collision"/>
      <geom mesh="link0_2" class="robot/collision"/>
      <body name="link1" pos="0.09012 -0.4024 0.2851 ">
        <inertial mass="18" pos="0.082346 0.12877 0.0031569" fullinertia="0.30659 0.27541 0.38967 -0.13505 0.0094039 -0.0026302"/>
        <joint name="joint1" axis="0 0 1" />
        <!-- link1可视化部分 -->
        <geom material="light_green" mesh="link1_1" class="robot/visual"/>
        <geom material="dark_grey" mesh="link1_2" class="robot/visual" pos="-0.09012 0.4024 -0.2376 "/>

        <!-- link1检测碰撞部分 -->
        <geom mesh="link1_1" class="robot/collision"/>
        <geom mesh="link1_2" class="robot/collision" pos="-0.09012 0.4024 -0.2376"/>
        <!-- link2部分 -->
        <body name="link2" pos="0.19798 -0.08  0.34101">
          <inertial mass="4.4846" pos="1.5706E-05 0.28708 -0.037366" fullinertia="0.18786 0.010046 0.19031 0.00010246 5.4337E-07 0.0033934"/>
          <joint name="joint2" range="-1.0628 1.7628" axis="0 1 0"/>
          <!-- link2可视化部分 -->
          <geom material="light_green" mesh="link2" class="robot/visual"/>
          <!-- link2检测碰撞部分 -->
          <geom mesh="link2" class="robot/collision"/>
          <!-- link3部分 -->
          <body name="link3" pos="0 0.08 0.68199 ">
            <inertial mass="6.0773" pos="0.17575 0.010672 0.00026208" fullinertia="0.012862  0.22848  0.22996 -0.0030293 0.010416 0.00054706"/>
            <joint name="joint3" range="-1.0628 1.7628" axis="0 1 0"/>
            <!-- link3可视化部分 -->
            <geom mesh="link3_1" material="light_green" class="robot/visual"/>
            <geom mesh="link3_2" material="dark_grey" class="robot/visual" />
            <geom mesh="link3_3" material="dark_grey" class="robot/visual"/>
            <!-- link3检测碰撞部分 -->
            <geom mesh="link3_1" class="robot/collision"/>
            <geom mesh="link3_2" class="robot/collision" />
            <geom mesh="link3_3" class="robot/collision" />
            <!-- link4部分 -->
            <body name="link4" pos="0.79748 -0.0088 -0.045">
              <inertial mass="2.0291" pos="-0.027031 0.094887 0.2319" fullinertia="0.012242 0.010335 0.010241 0.001837 0.00012713 -0.0002243"/>
              <joint name="joint4"/>
              <!-- link4可视化部分 -->
              <geom mesh="link4" material="light_green" class="robot/visual"/>
              <!-- link4检测碰撞部分 -->
              <geom mesh="link4" class="robot/collision"/>
              <body name="hand" pos="0 0 -0.085">
                <inertial mass="0.73" pos="-0.0047 -0.0526 -0.00212" diaginertia="0.001 0.0025 0.0017"/>
                <geom mesh="hand" material="off_white" class="robot/visual"/>
                <geom mesh="hand" class="robot/collision"/>
                <body name="gripper_left">
                  <inertial mass="0.015" pos="-0.0888 -0.082 -0.07244" diaginertia="2.375e-6 2.375e-6 7.5e-7"/>
                  <joint name="gripper_joint1" class="gripper" axis="0 -1 0"/>
                  <geom mesh="gripper_left_top" material="off_white" class="robot/visual"/>
                  <geom mesh="gripper_left" material="off_white" class="robot/visual"/>
                  <geom mesh="gripper_left_front" class="robot/collision"/>
                  <geom mesh="gripper_left_back" class="robot/collision"/>
                </body>
                <body name="gripper_right">
                  <inertial mass="0.015" pos="-0.0888 -0.082 0.07244" diaginertia="2.375e-6 2.375e-6 7.5e-7"/>
                  <joint name="gripper_joint2" class="gripper" axis="0 1 0"/>
                  <geom mesh="gripper_right_top" material="off_white" class="robot/visual"/>
                  <geom mesh="gripper_right" material="off_white" class="robot/visual"/>
                  <geom mesh="gripper_right_front" class="robot/collision"/>
                  <geom mesh="gripper_right_back" class="robot/collision"/>
                </body>
              </body>
            </body>
          </body>
        </body>
      </body>
    </body>
  </worldbody>

   <contact>
        <exclude body1="base_link" body2="link1"/>
        <exclude body1="link1" body2="link2"/>
        <exclude body1="link2" body2="link3"/>
        <exclude body1="link3" body2="link4"/>
        <exclude body1="link4" body2="hand"/>
    </contact>

<!--    <tendon>-->
<!--      <fixed name="split">-->
<!--        <joint joint="gripper_joint1" coef="0.5"/>-->
<!--        <joint joint="gripper_joint2" coef="0.5"/>-->
<!--      </fixed>-->
<!--    </tendon>-->

  <equality>
    <joint joint1="gripper_joint1" joint2="gripper_joint2" solimp="0.95 0.99 0.001" solref="0.005 1"/>
  </equality>

  <actuator>
    <general class="robot" name="actuator1" joint="joint1" gainprm="45" biasprm="0 -45 -45"/>
    <general class="robot" name="actuator2" joint="joint2" gainprm="45" biasprm="0 -45 -45" ctrlrange="-1.0628 1.7628"/>
    <general class="robot" name="actuator3" joint="joint3" gainprm="35" biasprm="0 -35 -35" ctrlrange="-1.0628 1.7628"/>
    <general class="robot" name="actuator4" joint="joint4" gainprm="45" biasprm="0 -45 -45" />
    <general class="robot" name="actuator5" joint="gripper_joint2" forcerange="-100 100" ctrlrange="0 255" gainprm="0.0172549 0 0" biasprm="0 -100 -10"/>
  </actuator>

</mujoco>
