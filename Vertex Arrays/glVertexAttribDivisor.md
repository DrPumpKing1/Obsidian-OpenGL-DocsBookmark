modify the rate at which generic vertex attributes advance during instanced rendering
```c
void glVertexAttribDivisor(GLuint index, GLuint divisor);
```
index -> specify the index of the generic vertex attribute
divisor -> specify the number of instances that will pass between updates of the generic attribute at slot index

modifies the rate at which generic vertex attributes advance when rendering multiple instances of primitives in a single draw call. If divisor is zero, the attribute at slot index advances once per vertex.