The `fs` library provides basic file read/write operations. A more robust version can be implemented later.  
# FS:read(filename)
Return the contents of the file `filename`.
# FS:write(filename, data)
Write `data` to `filename`. If the file does not exist, it will be created (the directory must exist, it is not created automatically).