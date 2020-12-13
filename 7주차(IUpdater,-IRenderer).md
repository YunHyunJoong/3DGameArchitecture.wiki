# 7주차(IUpdater, IRender)
IUpdater 인터페이스를 이용해서 NonRenderableObject도 계속해서 update될수 있게 함.

IRender 인터페이스를 이용해서 눈에 보이는 오브젝트 render해주는 변수들을 관리해주고,
IRender를 상속받고 이용하는 AddObject()함수를 통해서 눈에 보이는 오브젝트들을 등록해주려 함.

## IUpdater.h
```c++
class IUpdater
{
public:
	virtual void update() = 0;
};
```

## IRenderer.h
```c++
class IRender
{
public:
	virtual void render() = 0;
};
```