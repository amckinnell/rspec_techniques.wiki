```ruby
RSpec.describe SelectedItem do
  let(:item_cart) { default_item_cart }
  let(:site) { default_site }

  it "defaults site to the item cart's site" do
    selected_item = build(:selected_item, item_cart: item_cart, site: nil)

    expect { selected_item.save! }.to change(selected_item, :site).from(nil).to(item_cart.site)
  end
end
```