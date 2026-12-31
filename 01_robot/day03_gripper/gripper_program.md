# 

# Gripper Program

---

## CUP_Grip

### #0 : Grasp

- ### Input -> DI :10, Output -> RG2-0 Width 80 mm, 10 N, DO : 10

### #1 : Release

- ### Input -> DI : 01, Output -> RG2-0 Width 100 mm, 10 N, DO : 01

---

# Grip

### #0 : Grasp

* ### Input -> DI :10 & RG2-0 Width >= 40 mm, Output -> RG2-0 Width 80 mm, 15 N, DO : 10

### #1 : Release

* ### Input -> DI : 01 & RG2-0 Width <= 40 mm, Output -> RG2-0 Width 100 mm, 15 N, DO : 01

---

## bit : 0 / 1, 2가지, off / on



## 00  : Release

## 01 : Cup Grasp

## 10 : Block Grasp

## 11 : Board Marker Grasp

---

# # 키보드 용어

~ ~ tild

` back tic

@ 

# ^

&

|

*

\\

<

> 

/

:

;

---

# Grip_All

## #0 -> 00 : Release

* ### Input -> DI : 00, Output -> RG2-0 Width 100 mm, 10 N, DO : 00
  
  

## #1 -> 01 : Cup Grasp

- ### Input -> DI : 01, Output -> RG2-0 Width 80 mm, 10 N, DO : 01



## #2 -> 10 : Block Grasp

- ### Input -> DI : 10, Output -> RG2-0 Width 35 mm, 15 N, DO : 10
  
  

## #3 -> 11 : Board Marker Grasp

- ### Input -> DI : 11, Output -> RG2-0 Width 25 mm, 40 N, DO : 11

---




