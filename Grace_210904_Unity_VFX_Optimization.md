1. **Debug window**

   This is to check how optimized or expensive your VFX currently is, in terms of transparency overdraw.

   ► Unity > Window > Render Pipeline > Render Pipeline Debug (this will open a debug window)

   ► Debug Window > Rendering > Fullscreen Debug Mode > TransparencyOverdraw

   If blue = good, red = bad. Try to maintain maximum yellow.

  
  

2. **Optimization Pt. I**

   Lower the chances of planes overlapping one another.

   **Low Res option for translucency renderer**
  
   ► VFX Graph > Output Particle ____ (e.g. Quad, Octagon) > Inspector > HDRP > Low Resolution



3. **Optimization Pt. II**

   **Octagonal-shaped VFX**

   ► For round-shaped particles, switch 'Output Particle _____' to 'Octagon'
   
   This is so that there will be lesser overlapping of wasted "empty" space



4. **Optimization Pt. III**

   **Lessen the amount of planes spawning per second**

   ► Lower the values of 'Spawn Rate' and 'Capacity'
   
   Goal is to decide on the minimum of what we need the VFX to look acceptable
   

