## Интеграция в Rails

В этом примере параметры платежа (сумма в копейках и номер заказа) вводятся в форме,
после отправки которой пользователь перенаправляется на платежный шлюз Сбербанка.
В случае успешной оплаты, пользователь перенаправляется обратно на сайт, где
проверяется статус оплаты и, в случае успеха, пользователю показывается соответствующее сообщение.
В случае ошибки на каком-либо этапе оплаты, пользователь видит сообщение об ошибке.

```ruby
# Gemfile
gem 'sberbank-acquiring', github: 'panasyuk/sberbank-acquiring'
```

```ruby
# config/routes.rb
Rails.application.routes.draw do
  # GET  /sberbank_payments/new
  # GET  /sberbank_payments/notify
  # GET  /sberbank_payments/success
  # POST /sberbank_payments

  resources :sberbank_payments, only: [:new, :create] do
    collection do
      get :success
      get :fail
    end
  end
end
```

```erb
<% # app/views/sberbank_payments/new.html.erb %>
<%= form_for :sberbank_payment, url: sberbank_payments_path, method: :post do |f| %>
<%= f.label :amount %>
<%= f.number_field :amount, placeholder: 'in cents', required: true %>
<%= f.label :order_number %>
<%= f.text_field :order_number, required: true %>
<%= f.submit %>
<% end %>
```

```erb
<% # app/views/sberbank_payments/fail.html.erb %>
Payment processing failed.
<%= link_to 'Back', new_sberbank_payment_path %>
```

```erb
<% # app/views/sberbank_payments/success.html.erb %>
Payment processing succeeded.
<%= link_to 'Back', new_sberbank_payment_path %>
```

```ruby
# app/controllers/sberbank_payments_controller.rb
class SberbankPaymentsController < ApplicationController
  before_action :validate_checksum!, only: :notify

  def fail; end
  def new; end

  def create
    register_params = sberbank_payment_params.to_unsafe_hash
    register_params[:return_url] = success_sberbank_payments_url
    register_params[:fail_url] = fail_sberbank_payments_url

    sberbank_response = sberbank_client.register(register_params)

    if sberbank_response.success?
      redirect_to sberbank_response.form_url
    else
      Rails.logger.error("Ошибка регистрации заказа. Сервер ответил: #{sberbank_response.http.body}")
      render :fail, status: :internal_server_error
    end
  rescue => e
    Rails.logger.error("Не удалось создать заказ. #{e.message}:\n#{e.backtrace}")
    render :fail, status: :internal_server_error
  end

  def success
    sberbank_reponse = sberbank_client.get_order_status_extended(params[:orderId])
    if sberbank_reponse.success? && sberbank_response.order_status == SBRF::Acquiring::ORDER_AUTHORIZED
      # Код обработки успешной оплаты
      # локальный заказ можно найти по sberbank_response.order_number
    else
      Rails.logger.error("Ошибка регистрации заказа. Сервер ответил: #{sberbank_response.http.body}")
      render :fail, status: :internal_server_error
    end
  rescue => e
    Rails.logger.error("Не удалось завершить оплату заказа. #{e.message}:\n#{e.backtrace}")
    render :fail, status: :internal_server_error
  end

  private

  def sberbank_payment_params
    params.require(:sberbank_payment).permit(:amount, :order_number)
  end

  def sberbank_client
    @sberbank_client ||=
      SBRF::Acquiring::Client.new(username: ENV['SBERBANK_USERNAME'], password: ENV['SBERBANK_PASSWORD'])
  end
end
```