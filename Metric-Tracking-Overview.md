# Prerequisites
For metric tracking to work:
1. Robot must extend OutliersRobot
2. RobotContainer must extend OutliersContainers
3. There must be a writeable thumbdrive in the RoboRio's USB port


# Adding Metric Tracking to a SubSystem
In this example, we'll use a simple Shooter subsystem.

## 1) Inherit From OutliersSubsystem
The framework for metric tracking is provided to subsystems via OutliersSubsystem:

    public class Elevator extends OutliersSubsystem {
     . . .  
    }

## 2) Declare Metrics
Since the metrics file has headers for import into Excel or other graphing tools, we need to tell the framework what metrics to expect:

    public class Elevator extends OutliersSubsystem {
       logMetrics("FlywheelSpeed", "TurretAngle", "HoodAngle");  
    }

## 3) Send Metrics
Metrics can be sent from anywhere in the code, but ideally they should be sent in updateDashboard since that's called regularly:

    public void updateDashboard() {
      metric("FlywheelSpeed", _flyWheelSpeed);
      metric("TurretAngle", _turretEncoder.getAngle());
      metric("HoodAngle", _hoodEncoder.getAngle());
    }

## 4a) Enable Tracking Programatically
Metric tracking is too expensive to leave it running ALL the time.
If you know you need to troubleshoot a particular subsystem, you can enable metric tracking programatically:

    enableMetrics(); 

## 4b) Enable Tracking via SmartDashboard
Usually it's better to enable metrics via the SmartDashboard, which you can do by setting the MetricTracker entry for you subsystem or command to True:
<img width="430" alt="Metric Screenshot" src="https://user-images.githubusercontent.com/599290/155261519-b4451c20-5d3c-4b1e-8fcd-e67d1b3ffa2a.PNG">

## 5a) Disable Tracking Programatically
    disableMetrics(); 

## 5b) Disable Tracking via SmartDashboard
