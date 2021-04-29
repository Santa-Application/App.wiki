프론트엔드에서 서버로 데이터를 요청할때 사용할 수 있는 API들에 대한 명세입니다. 추후 API를 수정하거나 추가할때 포멧을 지켜주시기 바랍니다. v1.0에서 현재 존재하는 FrontEnd API는 다음과 같습니다.
- authAPI : 회원가입, 로그인용 API
- mountainAPI : 산 정보 요청, 수정, 삭제를 위한 API
- profileAPI : 존재하는 회원정보 요청, 수정, 삭제를 위한 API
- regularPostAPI : 리뷰글들을 위한 API
- recruitPostAPI : 등산메이트 모집글 작성, 수정, 삭제를 위한 API

이 API들은 모두 `Thunk함수`와 연동이 되어있습니다. 본 프로젝트에서는 ActionCreator 함수 패턴을 사용하고 있기 때문에 데이터를 요청하고 상태를 변경할때는 직접적으로 API를 가지고 접근하는 것이 아니라 ActionCreator함수를 이용해서 통신하고 redux store에 접근합니다. 

- [Auth]()
- [Mountain]()
- [Profile]()
- [RegularPost]()
- [RecruitPost]()


## Auth
로그인, 회원가입, 로그아웃, 회원탈퇴의 기능을 할 수 있는 함수들입니다. 

1. `registerNewUserAsync(newUser)`: 

- 입력(newUser)
  - 회원 가입을 했을때 들어가는 값들이 들어갑니다. 이때 이 정보들은 formdata객체로 들어가야 합니다.
- 사용 방법
```
dispatch(registerNewUserAsync(newUser));
```

2. `signinUserAsync(User)`:

- 입력
   - `유저의 로그인 정보`를 객체로 받습니다. 정보는 객체로 들어오며 email, password가 있어야 합니다. 
- 사용 방법
```
dispatch(signinUserAsync(User));
```
3. `signoutUserAsync()`:

- 설명
  - 유저가 로그아웃을 할때 사용됩니다. 호출하면 사용자의 정보와 로그인 상태가 업데이트 됩니다 
```
dispatch(signoutUserAsync());
```

## Mountain
1. `getMountainAsync()`:

- 설명
   - 산에 대한 정보들을 요청합니다. DB에 있는 산에 대한 정보들이 들어있는 배열이 반환되고 상태가 변경됩니다. 
- 사용 방법
```
dispatch(getMountainAsync());
```

## Profile
1. `getUserProfileAsync(user)`:

- 입력
   - 사용자의 ID값, `_id`값을 받습니다. 
- 반환
  - `_id`와 일치하는 사용자의 정보가 DB에서 반환되어 redux store에 저장됩니다. 
- 사용 방법
```
dispatch(getUserProfileAsync(user));
```

## RegularPost
1. `getRegularPostsAsync()`:

- 입력
   - 입력이 따로 존재하지 않으며 최신 포스트들이 sort되어 최신순으로 배열에 담겨서 return됩니다.
- 반환
  - DB에 저장되어 있는 데이터가 `배열`의 형태로 return됩니다. 각 배열 안에는 `regularPost`, `publisherInfo` 이렇게 두가지 정보가 담겨있습니다. 
- 사용 방법
```
dispatch(getRegularPostsAsync());
```
2. `createRegularPostAsync(newPost)`:

- 입력
   - 새로 작성한 post의 데이터가 객체로 묶여서 들어옵니다. 
- 반환
  - DB에 저장하고 반환된 post에 대한 정보`regularPost`와 작성자인 `publisherInfo`가 함께 반환됩니다. 
- 사용 방법
```
dispatch(createRegularPostAsync(newPost));
```
3. `updateRegularPostAsync(postId, updatePost)`:

- 입력
   - 수정한 post의 `_id`값과 바껴진 정보가 담긴 객체`updatePost`를 받습니다. 
- 반환
  - DB에 수정된 post를 저장하고 반환된 post에 대한 정보`regularPost`와 작성자인 `publisherInfo`가 함께 반환됩니다.  
- 사용 방법
```
dispatch(updateRegularPostAsync(postId, updatePost));
```

4. `removeRegularPostAsync(id)`:

- 입력
   - 삭제하려고하는 post의 `_id`값을 입력으로 받습니다. 
- 반환
  - 따로 반환되는 값은 없습니다. 
- 사용 방법
```
dispatch(removeRegularPostAsync(id));
```

## RecruitPost

1. `getRecruitPostsAsync()`:

- 입력
   - 입력을 받지 않습니다. 
- 반환
  - redux store에 최신 모집글들이 배열의 형태로 저장되고 배열의 요소 안에는 `recruitPost`, `publisherInfo`의 프로퍼티로 정보가 담겨있습니다. 
- 사용 방법
```
dispatch(getRecruitPostsAsync());
```
2. `createRecruitPostAsync(newPost)`:

- 입력
   - 새로 작성된 모집글을 객체로 받습니다. 
- 반환
  - 작성되고 DB에 저장된 글`recruitPost`이 반환되고 글쓴이`publisherInfo`가 반환됩니다. 
- 사용 방법
```
dispatch(createRecruitPostAsync(newPost));
```
3. `updateRecruitPostAsync(postId, updatePost)`:

- 입력
   - `postId`: 수정하려고하는 글의 `_id`값
   - `updatePost`: 수정된 정보가 담긴 객체
- 반환
  - 수정되고 DB에 저장된 글`recruitPost`이 반환되고 글쓴이`publisherInfo`가 반환됩니다. 
- 사용 방법
```
dispatch(updateRecruitPostAsync(postId, updatePost));
```
4. `removeRecruitPostAsync(postId)`:

- 입력
   - `postId`: 수정하려고하는 글의 `_id`값
- 반환
  - 반환되는 값이 없이 DB와 redux store에서 정보가 삭제됩니다. 
- 사용 방법
```
dispatch(removeRecruitPostAsync(postId));
```
5. `toggleApplyRecruitingAsync(postId, applicantId)`

- 입력
   - `postId`: 신청하는 글의 `_id`
   - `applicantId`: 신청하는 user의 `_id`
- 반환
  - 신청하고 수정된 DB에 저장된 글`recruitPost`이 반환되고 글쓴이`publisherInfo`가 반환됩니다. 
- 사용 방법
```
dispatch(toggleApplyRecruitingAsync(postId, applicantId));
```