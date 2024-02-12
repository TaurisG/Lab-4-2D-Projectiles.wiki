# Goal
The goal of this lab is to use the Euler Method to model the position and velocity of a projectile that change with time.

# Overview
Here, we will apply the Euler Method to keep track of both position and velocity in the x and y axis against time. We will calculate the coefficient of air resistance for our projectile and use it to calculate the acceleration regarding air resistance.


## Projectile Motion

The coefficient of air resistance, $B_{2}v^2$ = $C\rho Av^2$. Where A is the cross-sectional area of the projectile, C is a constant equal to 0.5, and $\rho$ is the density of air, $1225kg/m^{3}$

We then have to calculate the acceleration of the projectile in both the x and y directions. Below is the code for calculating the y acceleration.
```python
def accel_resisty(vy,m,B2):
  g = 9.8
  if vy < 0:
    a = -g + (B2/m)*vy**2
  else:
    a = -g - (B2/m)*vy**2
  return a
```

Below is the code for the x acceleration.
```python
def accel_resistx(vx,m,B2):
  g = 9.8
  if vx < 0:
    a = (B2/m)*vx**2
  else:
    a = -(B2/m)*vx**2
  return a
```

After finding both accelerations, we can finally run the calculate function using the Euler Method. Below are the constants
```python
m = 20 #kg #what is a good value for the mass of a cannonball
r = 5 #cm #radius of cannonball

# enter acceleration
g = 9.8

# enter initial conditions
theta0_deg = 75 # degrees
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# determine the initial x and y velocities
v0x = np.sin(theta0)
v0y = np.cos(theta0)

# enter time step dt
dt = 0.2

```
And below is the code for the function.
```python
def calculate(x0,y0,v0x,v0y,dt,B2,m):
  vx = [v0x]
  vy = [v0y]
  x = [x0]
  y = [y0]
  t = [0]
  i = 1
  while y[i-1] >= 0:
    t.append(t[i-1] + dt)
    y.append(y[i-1] + vy[i-1]*dt)
    x.append(x[i-1] + vx[i-1]*dt)
    vy.append(vy[i-1] + accel_resisty(vy[i-1],m,B2)*dt)
    vx.append(vx[i-1] + accel_resistx(vx[i-1],m,B2)*dt)
    i = i + 1
  return x,y,vx,vy,t

x,y,vx,vy,t = calculate(x0,y0,v0x,v0y,dt,MyB2,m)
```


## Plotting
Below is the code for the four subplots showing the data.
```python
plt.figure(figsize=(8,6))
plt.title('Position and Velocity vs Time')
plt.subplot(2,2,1)
plt.plot(t,x,'r-',markersize=3,label='Horizontal Position')
plt.xlabel('Time')
plt.ylabel('X Position')
plt.legend()

plt.subplot(2,2,2)
plt.plot(t,y,'b-',markersize=3,label='Vertical Position')
plt.xlabel('Time')
plt.ylabel('Y Position')
plt.legend()

plt.subplot(2,2,3)
plt.plot(t,vx,'r--',markersize=3,label='Horizonatal Velocity')
plt.xlabel('Time')
plt.ylabel('X Velocity')
plt.legend()

plt.subplot(2,2,4)
plt.plot(t,vy,'b--',markersize=3,label='Vertical Velocity')
plt.xlabel('Time')
plt.ylabel('Y Velocity')
plt.legend()
```


## Exploring Range

```python
theta0_deg = np.arange(15,90,15)
y0 = 100
x0 = 0
v0 = 25
plt.figure()
for theta in theta0_deg:
  theta0 = np.radians(theta)
  v0x = v0*np.cos(theta0)
  v0y = v0*np.sin(theta0)
  x,y,vx,vy,t = calculate(x0,y0,v0x,v0y,dt,MyB2,m)
  plt.plot(x,y)
  plt.xlabel('X values')
  plt.ylabel('Y values')
```
