returns the information log for a shader object
```c
void glGetShaderInfoLog(GLuint shader, GLsizei maxLength, GLsizei *length, GLchar *infoLog);
```
shader -> specifies the shader object whose information log is to be queried
maxLength -> specifies the size of the character buffer for storing the returned information log
length -> returns the length of the string returned in infoLog (excluding the null terminator)
infoLog -> specifies an array of characters that is used to return the information log
returns the information log for the specified shader object. The information log for a shader object is modified when the shader is compiled