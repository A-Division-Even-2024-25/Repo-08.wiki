




![WhatsApp Image 2025-03-26 at 22 29 53_1e5f007a](https://github.com/user-attachments/assets/11966239-e501-4d28-87d0-e2441a9bd60b)
![morphchart](https://github.com/user-attachments/assets/357bd707-f5c8-4cfb-b3fc-8d44c861639e)
![conceptdesign](https://github.com/user-attachments/assets/eeb9195f-6939-4edc-8556-a03a53df74be)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>List of Functions</title>
    <style>
        table {
            border-collapse: collapse;
            width: 100%;
        }
        td, th {
            border: 1px solid #cccccc;
            padding: 8px;
            text-align: left;
        }
    </style>
</head>
<body>

<h1>List of Functions</h1>

<table>
    <thead>
        <tr>
            <th>Functions from User Perspective</th>
            <th>Functions from Designer Perspective</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>The robot should travel on the rope.</td>
            <td>It should use the wheel with gear mechanism.</td>
        </tr>
        <tr>
            <td>The robot should carry some load.</td>
            <td>It should be loaded from the front and unloaded from the slit in the down with the linkage mechanism.</td>
        </tr>
        <tr>
            <td>The robot should not fall while travelling.</td>
            <td>It should be well-balanced.</td>
        </tr>
        <tr>
            <td>The robot should unload at the destination.</td>
            <td>It should unload the load by detecting the destination.</td>
        </tr>
        <tr>
            <td>The robot should be semi-controlled.</td>
            <td>The Arduino should be used to make the robot semi-automatic.</td>
        </tr>
        <tr>
            <td>There should be an emergency stop.</td>
            <td>When there is an obstacle while travelling, it should stop without getting damaged.</td>
        </tr>
    </tbody>
</table>

</body>
</html>


## Problem Definition: 

The functions required for the robot include travelling along a rope while carrying and unloading a load using a linkage mechanism. It will be semi-automatic, controlled by an Arduino, and use a wheel with a gear mechanism for movement. Sensors will detect the destination for unloading and identify obstacles for an emergency stop. The robot will remain well-balanced to prevent falling and will reverse its direction to return to the starting point after unloading.