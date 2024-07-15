```app/controllers/users_controller.rb
def update
    if @user.update(user_params)
      redirect_to user_url(@user), notice: t('notices.user_updated')
    else
      render :edit
    end
  end
```