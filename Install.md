# XML
> libxml2 <br />

## 설치
`$sudo apt-get install libxml2-dev`
<br /><br />

## 컴파일
### 옵션 확인
`$xml2-config --cflags --libs`
- 결과
  > -I/usr/include/libxml2 <br />
  > -lxml2 <br />
<br />

## 크로스컴파일 환경구축
### 1. libxml2 압축파일 다운받기
`$git clone git://git.gnome.org/libxml2`
<br />

### 2. Autoconf
`$cd ./libxml2`<br />
`$./autogen.sh --host=타겟보드(ex: arm-linux-gnueabihf) CC=크로스컴파일러(ex: arm-linux-gnueabihf-gcc) --without-python --without-icu --prefix=라이브러리를 설치하고 싶은 경로(설정 안하면 Default: /usr/local/include/)`
<br />

### 3. 설치
`$make`<br />
`$sudo make install`
<br />

### 4. 크로스컴파일
`$arm-linux-gnueabihf-gcc -o xml xml.c -I/usr/local/include/libxml2 -lxml2`
<br /><br />
