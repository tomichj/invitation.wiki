You can issue multiple invitations to the same resource at once.

```erb
<div id="invitation" class="new">

  <p>
    Issue an invitation to join <%= @invite.invitable.invitable_name %>
  </p>

  <%= form_for @invite, url: invites_path do |f| %>
      <%= f.hidden_field :invitable_id, value: @invite.invitable_id %>
      <%= f.hidden_field :invitable_type, value: @invite.invitable_type %>

      <%= email_field_tag 'invite[emails][]' %>
      <%= email_field_tag 'invite[emails][]' %>
      <%= email_field_tag 'invite[emails][]' %>

      <%= f.submit 'Send' %>
  <% end %>

</div>
```