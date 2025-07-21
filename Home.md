Welcome to the test wiki!
## 例1：RM65b(这个产品的URDF文件做的十分的垃圾)
#### 下面是这个URDF文件中的一些代码的节选

```
<?xml version="1.0" encoding="utf-8"?>
<robot
  name="rm_65_b_description">
  <link
    name="base_link">
    <inertial>
      <origin
        xyz="-0.000433277303987328 -3.54664423471128E-05 0.0599427668933796"
        rpy="0 0 0" />
      <mass
        value="0.841070778135659" />
      <inertia
        ixx="0.0017261110801622"
        ixy="2.52746264980217E-06"
        ixz="-3.67690303614961E-05"
        iyy="0.00170987405835604"
        iyz="1.67996364994424E-06"
        izz="0.000904023422915791" />
    </inertial>
    <visual>
      <origin
        xyz="0 0 0"
        rpy="0 0 0" />
      <geometry>
        <mesh
          filename="/home/yuan/Documents/pro7ect/urdff/rm_models-main/RM65/urdf/rm_65_b_description/meshes/base_link.STL" />
      </geometry>
      <material
        name="">
        <color
          rgba="1 1 1 1" />
      </material>
    </visual>
    <collision>
      <origin
        xyz="0 0 0"
        rpy="0 0 0" />
      <geometry>
        <mesh
          filename="/home/yuan/Documents/pro7ect/urdff/rm_models-main/RM65/urdf/rm_65_b_description/meshes/base_link.STL" />
      </geometry>
    </collision>
  </link>
  <link
    name="Link1">
    <inertial>
      <origin
        xyz="1.2226305431569E-08 0.0211079974844683 -0.0251854220842269"
        rpy="0 0 0" />
      <mass
        value="0.593563443690403" />
      <inertia
        ixx="0.00126614120341847"
        ixy="-1.294980943835E-08"
        ixz="-9.80120923066996E-09"
        iyy="0.00118168178300364"
        iyz="-0.00021121727444415"
        izz="0.00056135241627747" />
    </inertial>
    <visual>
      <origin
        xyz="0 0 0"
        rpy="0 0 0" />
      <geometry>
        <mesh
          filename="/home/yuan/Documents/pro7ect/urdff/rm_models-main/RM65/urdf/rm_65_b_description/meshes/link1.STL" />
      </geometry>
      <material
        name="">
        <color
          rgba="1 1 1 1" />
      </material>
    </visual>
    <collision>
      <origin
        xyz="0 0 0"
        rpy="0 0 0" />
      <geometry>
        <mesh
          filename="/home/yuan/Documents/pro7ect/urdff/rm_models-main/RM65/urdf/rm_65_b_description/meshes/link1.STL" />
      </geometry>
    </collision>
  </link>
  <joint
    name="joint1"
    type="revolute">
    <origin
      xyz="0 0 0.2405"
      rpy="0 0 0" />
    <parent
      link="base_link" />
    <child
      link="Link1" />
    <axis
      xyz="0 0 1" />
    <limit
      lower="-3.1"
      upper="3.1"
      effort="60"
      velocity="3.14" />
  </joint>

```

#### 关键指令：

## 1. robot: 
#### 类似于C语言中的main函数
```
<robot
 name="rm_65_b_description">
...
</robot>
```
## 2. link: 
#### 描述机器人连杆的性质
```
   <link
    name="base_link"> 
	<inertial>
      <origin
        xyz="-0.000433277303987328 -3.54664423471128E-05 0.0599427668933796"
        rpy="0 0 0" />
      <mass
        value="0.841070778135659" />
      <inertia
        ixx="0.0017261110801622"
        ixy="2.52746264980217E-06"
        ixz="-3.67690303614961E-05"
        iyy="0.00170987405835604"
        iyz="1.67996364994424E-06"
        izz="0.000904023422915791" />
    </inertial>
	<visual>
      <origin
        xyz="0 0 0"
        rpy="0 0 0" />
      <geometry>
        <mesh
          filename="/home/yuan/Documents/pro7ect/urdff/rm_models-main/RM65/urdf/rm_65_b_description/meshes/base_link.STL" />
      </geometry>
      <material
        name="">
        <color
          rgba="1 1 1 1" />
      </material>
    </visual>
    <collision>
      <origin
        xyz="0 0 0"
        rpy="0 0 0" />
      <geometry>
        <mesh
          filename="/home/yuan/Documents/pro7ect/urdff/rm_models-main/RM65/urdf/rm_65_b_description/meshes/base_link.STL" />
      </geometry>
    </collision>
	</link>
```
#### 对于每一个link来说都有相对应的坐标框架(frame), 为了简单描述在此之后将其称为局部坐标系，与此对应的是全局坐标系。在进行动力学计算中现有的算法对于机器人动力学的描述都是基于局部坐标系计算的，因此在URDF文件描述动力学特征的时候都用的是局部坐标系下的物理量。
### intertial: 
#### 这个关键字描述的是物体的物理属性。其中 origin 表示的是物体的质心(不知道为什么质心的参数中会有rpy)；mass 表示的是该link的质量；inertia 表示的是这个link 的惯量积矩阵中的元素。
### visual & collision: 
#### 用于仿真和使用算法验证碰撞对的属性，引用到相应的mesh文件之外可以定义机器人的视觉和碰撞属性

## 3. joint: 
#### 描述机器人关节的性质

```
<joint
    name="joint1"
    type="revolute">
    <origin
      xyz="0 0 0.2405"
      rpy="0 0 0" />
    <parent
      link="base_link" />
    <child
      link="Link1" />
    <axis
      xyz="0 0 1" />
    <limit
      lower="-3.1"
      upper="3.1"
      effort="60"
      velocity="3.14" />
  </joint>
```

## type: 
#### 描述的是这个关节的种类；这里给出的种类是revolute，意思是这个关节可以使得机器人的下一根连杆绕着一根轴旋转，除此之外还有其他种类的关节在此之后会一步步地介绍

## parent & child: 
#### 关节是用来承上启下的，这个关键字描述的是joint和link的关系

## origin: 
#### 该关键字描述的是每个link的坐标框架相对于其parent的坐标框架的变化(当关节角度位于0位置时)

## axis: 
#### 旋转轴相对于新坐标系的朝向, 这里表示的意思是这个关节是沿着child link坐标系下的z轴的方向进行旋转

## limit: 
#### 关节运动形态的限制