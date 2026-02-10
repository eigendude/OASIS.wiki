## Support request

Dear Adafruit support,

I ordered an MPU 6050 accelerometer/gyroscope IMU back in December.

When it shipped, I measured acceleration flat on a table, and it reported 7.8m/s², which puts me about 700km into space.

Flipping it upside down, it measured 11.8m/s², so the bias is a whopping 2m/s² in a single axis.

Well, challenge accepted. I used a clustering algorithm to measure 3D gaussians at all orientations, then fit an ellipsoid to the measurements, in order to calculate an affine transformation in the form Ax̄+b. I also calculated a 12x12 covariance matrix in the twelve A, b parameters (a11, a12, a13, a21, ..., b1, b2, b3).

For my robotic LEGO train (motion constrained to the x axis), I wrote a basic Kalman filter that takes raw, biased IMU measurements and the affine transformation with all covariances, along with ZUPT reorientation, to estimate an optimal "true" acceleration vector with gaussian uncertainty.

And predictably, the results were terrible, the acceleration was basically noise, and the uncertainty grew to ±20mph after a couple seconds along the track. But the ZUPT worked, so I could at least measure NO motion at ±0.1mph uncertainty.

Anyways, I'm giving up and seeking a replacement. Does Adafruit offer warranty replacements on sensor breakout boards? If not, I'm happy to give Adafruit more business and buy a second. But is an MPU 6050 really the right way to go, given the insane factory error I got with my first one?

Thanks,
Garrett

## Photo of MPU 6050 IMU and MMC5983MA magnetometer

![1000005779](https://github.com/user-attachments/assets/3ad2ee03-e017-4ce4-bf1e-d507264efafa)

## Photo of just the IMU

![PXL_20251227_065154703](https://github.com/user-attachments/assets/6eb926cd-92ad-4373-8c0b-7c718056e7d5)
