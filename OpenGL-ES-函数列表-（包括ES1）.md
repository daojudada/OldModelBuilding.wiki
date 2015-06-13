###A
###B
###C
glColorPointer(int size,int type,int stride,Buffer pointer)  
传入颜色数据  
glCullFace(GL10.GL_BACK)  
明确指明“忽略“哪个面  
###D
glDrawArrays(int mode, int first, int count)   
使用VetexBuffer 来绘制，顶点的顺序由vertexBuffer中的顺序指定。  
glDrawElements(int mode, int count, int type, Buffer indices)   
可以重新定义顶点的顺序，顶点的顺序由indices Buffer 指定。  
###E
glEnable()  
启用某项设置  
###F
glFrontFace(GL10.GL_CCW)  
指面的正反，GL_CCW表示逆时针为正，GL_CW表示顺时针为正  
###G
###H
###I
###J
###K
###N
glNormalPointer(int type, int stride, Buffer pointer)  
传入法向量数据  
###T
glTexCoordPointer(int size, int type, int stride, Buffer pointer)  
传入材质数据  
###V
glVertexPointer(int size, int type, int stride, Buffer pointer)   
传入顶点数据  