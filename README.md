# Image Archive: 배포 안내

여러 사람이 함께 쓰는 이미지 아카이브입니다.

- **저장:** 사진과 정보는 Supabase(무료)에 저장합니다.
- **사이트:** GitHub Pages(무료)에 올립니다.

**권한**
- 초대받은 멤버만 로그인할 수 있습니다.
- 멤버는 누구나 사진을 보고, 올리고, 제목·태그·메모를 고칠 수 있습니다.
- 삭제는 사진을 올린 사람만 할 수 있습니다.

## 1. Supabase 만들기 (약 5분)

1. https://supabase.com 에 가입한 뒤 **New project**를 만듭니다.
   - 이름은 자유입니다.
   - 지역은 *Northeast Asia (Seoul)*을 고르세요.
   - DB 비밀번호는 따로 잘 보관하세요.
2. 왼쪽 메뉴에서 **SQL Editor → New query**로 들어갑니다. 이 폴더의 `setup.sql` 내용을 전부 붙여넣고 **Run**을 누릅니다.
   - 실행이 끝나면 테이블, 사진 저장 공간(버킷), 권한 규칙이 만들어집니다.
3. **Authentication → Sign In / Providers**에서 **Allow new users to sign up**을 끕니다.
   - 이렇게 해야 초대한 사람만 들어올 수 있습니다.
4. **Project Settings → API**에서 두 값을 복사합니다.
   - **Project URL**
   - **anon public** 키: 공개용 키라서 사이트 코드에 넣어도 됩니다. *service_role* 키는 절대 넣지 마세요.
5. `index.html`을 텍스트 편집기로 열고, 스크립트 맨 위의 두 줄을 복사한 값으로 바꿉니다.
   ```js
   const SUPABASE_URL = 'https://abcd1234.supabase.co';
   const SUPABASE_ANON_KEY = 'eyJhbGciOi...';
   ```

## 2. GitHub Pages에 올리기 (약 3분)

1. https://github.com 에 로그인한 뒤 **New repository**를 누릅니다.
   - 이름은 예를 들어 `archive`로 하고, **Public**을 고릅니다.
2. 새 저장소 화면에서 **uploading an existing file**을 누르고, `index.html` 하나만 끌어다 놓은 뒤 **Commit changes**를 누릅니다.
   - `setup.sql`과 이 안내서는 올리지 않아도 됩니다.
3. **Settings → Pages**로 갑니다. **Branch: main / (root)**를 고르고 **Save**를 누릅니다.
4. 1~2분 뒤 주소가 생깁니다. `https://<GitHub아이디>.github.io/archive/` 형식입니다.

## 3. 로그인 주소 연결 + 멤버 초대

1. Supabase의 **Authentication → URL Configuration**으로 갑니다.
   - **Site URL**: 위의 GitHub Pages 주소를 넣습니다.
   - **Redirect URLs**: 같은 주소를 추가합니다.
2. **Authentication → Users → Invite user**에서 본인과 함께 쓸 사람들의 이메일을 초대합니다.
3. 초대 메일의 링크를 누르면 바로 로그인됩니다. 다음부터는 사이트에서 이메일을 입력하면 로그인 링크가 옵니다.

## 4. iPhone에서 쓰기

- Safari에서 사이트를 열고 **공유 → 홈 화면에 추가**를 누르면 앱처럼 쓸 수 있습니다.
- 카메라 아이콘을 누르면 **사진 찍기 / 사진 보관함**을 고를 수 있습니다.

## 참고

- **무료 한도:** 저장 공간 1GB, 전송량 월 5GB입니다. 넘으면 Supabase 유료 플랜이 필요합니다.
- **무료 일시정지:** 무료 프로젝트는 일주일 넘게 아무도 접속하지 않으면 일시정지됩니다. 대시보드에서 **Restore**를 누르면 다시 켜집니다.
- **로그인 메일 한도:** 무료 기본 메일은 시간당 몇 통으로 제한됩니다. 사람이 많으면 Authentication → SMTP에서 따로 메일 서비스를 연결하세요.
- **사이트 고치기:** `index.html`을 고친 뒤 GitHub에서 같은 파일을 다시 업로드하면 됩니다.
