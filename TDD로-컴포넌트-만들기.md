# TDD로 즐겨찾기 버튼 만들기

네이버 지도의 즐겨찾기 버튼을 TDD로 만들어 본다.

![image](https://user-images.githubusercontent.com/34911173/126661884-0a1c03ec-09ec-40e9-881c-ca23dbd49920.png)

## 조건

즐겨찾기 버튼은 다음과 같은 조건을 가진다.

1. 즐겨찾기 이름을 랜더링 한다.

2. data로 받은 즐겨찾기 아이템 개수를 랜더링 한다.

## 테스트 설계

즐겨찾기 이름과 아이템 개수는 mock을 만들어서 props로 넘겨준다.

데이터는 부모가 될 즐겨찾기 리스트에서 넘겨줄 예정이기에 props로 넘겨주는것이 적절해 보인다.

## 테스트 코드

```javascript
import React from 'react';
import { render } from '@testing-library/react';
import FavoriteButton from './FavoriteButton';

describe('FavoriteButton', () => {
  const sampleFavorite = {
    id: 1,
    favoritename: '맛집 리스트',
    ownerid: 1,
    createdtime: '2021-07-16T14:28:58.000Z',
    length: 4,
  };
  it('has title and count', () => {
    const { getByText } = render(<FavoriteButton favorite={sampleFavorite} />);
    getByText('맛집 리스트');
    getByText('4');
  });
});
```

`sampleFavorite`라는 mock props를 만들어주고 FavoriteButton에 rendering시켜줍니다.

이때 `favoritename`인 **맛집 리스트**와 `length`인 **4**가 잘 랜더링 됐는지 `getByText`로 확인해줍니다. 

테스트에 통과할 수 있도록 FavoriteButton컴포넌트를 작성해줍니다.

이후 yarn test를 입력하면

![image](https://user-images.githubusercontent.com/34911173/126749821-7412aa8d-ad96-4024-980e-aa6434b7ade6.png)

위와 같이 테스트를 통과하게 됩니다.