# You want to get exceptions in development, but not in production.
 ```` 
  unless Rails.application.config.consider_all_requests_local
    rescue_from ActionController::RoutingError, with: -> { render_404  }
  end
 ```` 