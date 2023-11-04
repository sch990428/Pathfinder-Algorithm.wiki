# 선형 자료구조 (Linear)
하나의 데이터 뒤에 하나의 자료가 존재하는 자료구조
ex) 배열, 리스트, 스택, 큐 등

## 배열 (Array)
![image](https://github.com/sch990428/Pathfinder-Algorithm/assets/87369656/8bee9d31-4be3-497a-abcd-6c071f7934c8)
메모리 주소가 연속되는 것을 전제하기 때문에 각 원소에 빠른 접근이 가능하지만, 크기를 늘리고 줄이는 것이 불가능하다.

## 동적 배열 (Dynamic Array)
![image](https://github.com/sch990428/Pathfinder-Algorithm/assets/87369656/a93ac5bc-10c6-41c3-95d5-d661fde77de0)
기존의 배열 공간이 가득 차면 자동으로 사이즈를 늘리는 동적인 배열이다.
배열의 사이즈를 늘리는 경우, 연속된 새로운 공간으로 데이터를 이동해야 한다.
이동 비용을 최소화하기 위해서 사용될 공간보다 대략 1.5~2배의 크기로 메모리를 할당하여 이동을 수행하는 횟수를 낮춘다.
이 때문에 메모리 낭비가 발생할 수 있으며, 연속된 공간의 중간 위치에 새로운 데이터를 삽입하거나 삭제하는 것이 어렵다.

## 연결 리스트 (Linked List)
![image](https://github.com/sch990428/Pathfinder-Algorithm/assets/87369656/166fcc01-ebc7-4b23-a3fa-7523fc0fcf5b)
연결 리스트는 연속되지 않은 메모리 공간을 데이터 수만큼 할당하여 다음 노드의 주소 값을 부여해 연결하는 자료구조이다.
중간 위치 삽입과 삭제에 유리하지만, 중간 위치의 공간을 바로 찾기(Random Access)는 어렵다.

# 비선형 자료구조 (NonLinear)
하나의 데이터 뒤에 여러 데이터가 존재하는 자료구조
ex) 트리, 그래프 등