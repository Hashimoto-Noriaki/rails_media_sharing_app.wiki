### trait

```
 1) User passwordがない時 エラーが発生する
     Failure/Error: let(:user) {build(:user,:email, password: nil)}
     
     KeyError:
       Trait not registered: "email"
```
https://qiita.com/Hashimoto-Noriaki/items/fb047ad54be4a4403eb6

### KeyError: Factory not registered: "user"

https://qiita.com/H-Iida/items/8132d1cd493d0c4e85a0

```spec/spec_helper.rb
RSpec.configure do |config|
  config.before(:all) do
    FactoryBot.reload
  end
end
```