# Calculation 

## Area of Model : 547.704 inch^2
## Volume of Model : 65.616 inch^3
## Mass of Model : 1.076 Kg

## Stepper  motor calculation for disc rotation : 
### V = 3.14 x r^2 x h
###   = 3.14 x(5)^ 2 x 0.5
### V = 39.25 inch^3

### m = V x density of acrylic sheet
### =39.25 x 1.19 
### =46.7075/1000
### m = 0.0467 Kg

## Mass of 12 gems = 0.0178 Kg

## Torque due to stepper
### T= F x R
### F= Coeffecient of friction between two acrylic sheets x m x factor of safety
###   = 0.3 x 0.0645x 1.5
###  F =0.029025N
### T=F x R = 0.029025 x 5 
###  =0.145125Ncm


## Servo  motor calculation for movement of slider: 
### V = l x b x h
###   = 16 x 3 x 1
### V = 42 cm^2
### m = 42 x 1.19
### m = 49.98/1000
### M = 0.0499 Kg

## F = M
### F = 0.0499 Kg

## Torque : 
## Torque due to servo
### T = F x R x factor of safety
###  =0.0499 x 16 x 1.5
### T = 1.1976 Ncm


## ADAPTER CALCULATIONS
|Component|voltage|current|
|---------|-------|-------|
|servo|4.8-6V|600mA|
|stepper|12-24V|1.7A|
|arduino nano|5V|40mA|
| sensor|2.7-5.5V|20mA|

 5V components (servo, arduino ,sensor)
###   (20+40+600) x 10^-3 x (1.5)
###    0.99 ~ 1A

for 12v(stepper)
###   1.7 x 1.5
###    2.55 ~ 3A


