cd C:\emsdk
emsdk_env.bat

cd C:\Users\myNet\OneDrive\Desktop\ABI-WEBASSEMBLY

emcc suma.cpp -o suma.js -s EXPORTED_FUNCTIONS="['_sumar']" -s EXPORTED_RUNTIME_METHODS="['ccall','cwrap']"

python -m http.server 8000