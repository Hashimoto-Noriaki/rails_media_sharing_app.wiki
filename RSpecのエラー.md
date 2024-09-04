### trait

```
 1) User passwordがない時 エラーが発生する
     Failure/Error: let(:user) {build(:user,:email, password: nil)}
     
     KeyError:
       Trait not registered: "email"
```
https://qiita.com/Hashimoto-Noriaki/items/fb047ad54be4a4403eb6

### 