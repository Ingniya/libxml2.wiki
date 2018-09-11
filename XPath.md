## XPath
### 라이브러리
```c
#include <xpath.h>
#include <xpathinternals.h>
```
<br />

### 타입
```c
xmlXPathContextPtr xpathCtx;
```
* xmlDoc타입의 노드 경로를 XPath식 경로로 바꿔서 지정
<br />

```c
xmlXPathObjectPtr xpathObj;
```
* 해당 XPath 표현식을 실행한 결과들을 모아놓은 주소를 저장하는 포인터
<br />

```c
xmlNodeSetPtr nodes;
```
* XPath 결과에 해당되는 노드들의 정보들이 모여있는 주소를 저장하는 포인터
<br />
<br />

### 함수
```c
1: xmlXPathContextPtr xpathCtx;
2: 
3: xpathCtx = xmlXPathNewContext(doc);
4: if(xpathCtx == NULL){
5: 	perror("Error : Unable to create new XPath context\n");
6:     return -1;
7: }
8: 
9: xmlXPathObjectPtr xpathObj;
10: xmlChar *xpathExpr = "//Modulator"
11:
12: xpathObj = xmlXPathEvalExpression(xpathExpr);
13: if(xpathOjb == NULL){
14: 	perror("Error: UNABLE to evaluate XPath expression\n");
15: 	xmlXPathFreeContext(xpathCtx);
16:
17: 	return -1;
18: }
```
**<3>**
* doc타입의 node경로를 XPath 경로로 문맥변경
<br />

**<4 ~ 7>**
* 에러처리
<br />

**<10>**
* xpath 경로 표현
<br />

**<12>**
```c
xmlXPathObjectPtr xmlXPathEvalExpression (const xmlChar *str,
					xmlXPathContextPtr ctxt);
```
* str 
  > xpath 표현식 <br />

* 리턴값
  > 성공 : 주소값
  > 실패 : NULL<br />
<br />

**<13 ~ 18>**
* 에러처리
<br />
<br />

```c
1: xmlNodeSetPtr nodes;
2: nodes = xpathObj->nodesetval;
3: if(nodes->nodeNr != 1){
4: 	fprintf(stderr, "nodeNr is not 1 :: %d\n", nodes->nodeNr);
5: 	printf("Expression : %s\n", (char *)xpathExpr);
6: 
7: 	xmlXPathFreeObject(xpathObj);
8: 	xmlXPathFreeContext(xpathCtx);
9:
10: 	return -1;
11: }
```
**<2>**
* 표현식에 부합하는 노드들을 모아놓은 집합체주소 저장
<br />

**<3 ~ 11>**
* 에러처리
* nodes->nodeNr : 부합하는 노드들의 갯수
<br />
<br />
