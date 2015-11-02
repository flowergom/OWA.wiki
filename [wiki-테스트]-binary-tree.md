#### 이진 트리

이진 트리(binary tree)는 한 노드가 최대 2개의 자식 노드를 가지는 트리를 말하며 첫 번째 노드는 부모(parent), 자식 노드는 왼쪽(left), 오른쪽(right)라고 불립니다.

Binary Tree Example
•루트 이진 트리(rooted binary tree)는 모든 노드의 자식이 최대 2개인 루트를 가진 트리입니다.
•포화 이진 트리(full binary tree)는 모든 노드가 2개의 자식 노드를 가지며 모든 레벨이 꽉 찬 트리입니다.
•완전 이진 트리(complete binary tree)는 포화 이진 트리같이 모든 레벨이 꽉 찬 트리는 아니지만 모든 노드가 2개의 자식 노드를 가지는 트리입니다.

##### 테스트 코드 
```
preorder(node)
	print node->value
	if node->left != null then
		preorder(node->left)
	elseif node->right != null then
		preorder(node->right)
	end
end
```
![binary Tree ](https://github.com/flowergom/OWA/blob/master/Exercise/Week1/kcased/chapter0.jpg)