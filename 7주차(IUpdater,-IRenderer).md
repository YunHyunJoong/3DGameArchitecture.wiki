# 7주차(IUpdater, IRenderer)
IUpdater 인터페이스를 이용해서 NonRenderableObject도 계속해서 update될수 있게 함.

IRenderer 인터페이스를 이용해서 눈에 보이는 오브젝트 render해주는 변수들을 관리해주고,
IRenderer를 상속받고 이용하는 AddObject()함수를 통해서 눈에 보이는 오브젝트들을 등록해주려 함.