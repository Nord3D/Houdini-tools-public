# Subdiv Edge Groups Transfer
![](https://github.com/Nord3D/Houdini-tools-public/blob/097c1554cfc210b36db7b9078a82a240cc59053a/Nord%20Tools/Polygon/Subdiv%20Edge%20Groups%20Transfer/2026-12-28_13-30.png)

Позволяет "протащить" имеющиеся на исходной геометрии едж группуы через сабдив (который, с depth>0, неизменно херит эдж группы).

В первый вход подаётся сабдивиженная нодой subdivide геометрия; 
во второй — исходная геометрия с эдж группами.
Параметры "Algorithm" и "Depth" должны соответствовать (скажем, через relative reference).

Проверено в Houdini 21, 22; теоретически, должно работать и в других версиях.
