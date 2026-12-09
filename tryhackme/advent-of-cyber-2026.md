# Advent of Cyber 2026 - TryHackMe

My Youtube list doing the challenges: https://www.youtube.com/watch?v=saXhY38XEvs&list=PLAL4HMfyLj-k

## SQ1: The Unwinnable Game

Full walkthrough: https://youtu.be/gOpxltlWgtA

## SQ2: Box Office

I started by checking the video using the strings command and found a hidden poem at the end of the file along with a hexadecimal ELF header

The poem hinted at replacing the first 64 bytes of the video with the provided header, so I used Python to recover the ELF executable

After running the executable, I discovered a Sokoban puzzle where four crates needed to be pushed onto specific letter tiles

I had a Python script using BFS to find the correct movement sequence and executed it to solve the puzzle

```python
from collections import deque
p=open('/mnt/data/work/recovered.elf','rb').read();b=0xd65176-0x400000
G={(x,y):chr(p[b+y*76+x]^((11*x+29*y+55)&255)) for y in range(28) for x in range(76)}
walk={pos for pos,c in G.items() if c!='#'}
start=next(pos for pos,c in G.items() if c=='@'); boxes=tuple(next(pos for pos,c in G.items() if c==letter) for letter in 'abcd'); goals={pos:c for pos,c in G.items() if c in 'BCDFGHIJ'}
D=[(0,-1,'w'),(0,1,'s'),(-1,0,'a'),(1,0,'d')]
def reach(pos,bs):
 q=[pos]; paths={pos:''}
 for x,y in q:
  for dx,dy,k in D:
   n=(x+dx,y+dy)
   if n in walk and n not in bs and n not in paths:paths[n]=paths[(x,y)]+k;q.append(n)
 return paths
walk=set(reach(start,()))
valid=set(goals);q=list(valid)
for x,y in q:
 for dx,dy,k in D:
  n=(x-dx,y-dy); stand=(x-2*dx,y-2*dy)
  if n in walk and stand in walk and n not in valid:valid.add(n);q.append(n)
print('walk',len(walk),'valid',len(valid),start,boxes,goals,flush=True)
initial=(start,boxes); q=deque([initial]); prev={initial:None}; seen={(min(reach(start,boxes)),boxes)}; solutions={}
while q:
 state=q.popleft();pos,bs=state
 if all(b in goals for b in bs) and list(bs)==sorted(bs):
  if bs not in solutions:
   path=''; s=state
   while prev[s]:s,k=prev[s];path=k+path
   letters={b:l for b,l in zip(bs,'ABCD')};code=''.join(letters.get(p,c) for p,c in goals.items());code=code[:3]+'-'+code[3:];solutions[bs]=(code,path);print('SOL',code,bs,len(path),path,flush=True)
 paths=reach(pos,bs)
 for i,(x,y) in enumerate(bs):
  for dx,dy,k in D:
   stand=(x-dx,y-dy);t=(x+dx,y+dy)
   if stand not in paths or t not in valid or t in bs:continue
   nb=bs[:i]+(t,)+bs[i+1:]; n=(x,y);ns=(n,nb);key=(min(reach(n,nb)),nb)
   if key not in seen:seen.add(key);prev[ns]=(state,paths[stand]+k);q.append(ns)
print('states',len(seen),'solutions',len(solutions))
```

**Ans: `BCA-BGHCD`**
