# app/controllers/welcome_controller.rb
class WelcomeController < ApplicationController
  def index
    @nome = "João"
    render template: "welcome/index"
  end
end
# config/routes.rb
Rails.application.routes.draw do
  get '/welcome', to: 'welcome#index'
end
class WelcomeController < ApplicationController
  def index
    render text: "Olá, mundo!"
  end
end
