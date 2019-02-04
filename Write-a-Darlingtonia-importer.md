## Darlingtonia Importer Goals:

  * Write a CSV importer using the [darlingtonia](https://github.com/curationexperts/darlingtonia) ruby gem
  * Be able to point to the parts of the importer 

## Setup

### (OPTIONAL) Save your current changes

If you have changes in your current branch -- you can check on this via `git status` -- you'll want to save those before starting this lesson (which uses a separate branch):

 * `git checkout -b your_branch_name`
 * `git add .`
 * `git commit -m 'checkpoint before beginning darlingtonia importer'`

### Check out working branch

`git checkout simple_importer`

> NOTE: If you make experimental changes and want to get back to the minimal code state necessary to run this lesson, you can check the starting code out again using:  
`git checkout simple_importer`

## 1. Write a test for the darlingtonia importer
Since we want to achieve the same goals for our second importer, the test is going to look pretty familiar. 
Make a file in the `spec/importers` folder called `darlingtonia_importer_spec.rb` and paste the following content into it:

```ruby
# frozen_string_literal: true

require 'rails_helper'
require 'active_fedora/cleaner'

RSpec.describe ModularImporter, :clean do
  let(:modular_csv) { 'spec/fixtures/csv_import/modular_input.csv' }
  let(:user) { ::User.batch_user }

  before do
    ENV['IMPORT_PATH'] = File.expand_path('../fixtures/images', File.dirname(__FILE__))
  end

  it "imports a csv" do
    expect { ModularImporter.new(modular_csv).import }.to change { Work.count }.by 3
  end

  it "puts the title into the title field" do
    ModularImporter.new(modular_csv).import
    expect(Work.where(title: 'A Cute Dog').count).to eq 1
  end

  it "puts the url into the source field" do
    ModularImporter.new(modular_csv).import
    expect(Work.where(source: 'https://www.pexels.com/photo/animal-blur-canine-close-up-551628/').count).to eq 1
  end

  it "creates publicly visible objects" do
    ModularImporter.new(modular_csv).import
    imported_work = Work.first
    expect(imported_work.visibility).to eq 'open'
  end

  it "attaches files" do
    allow(AttachFilesToWorkJob).to receive(:perform_later)
    ModularImporter.new(modular_csv).import
    expect(AttachFilesToWorkJob).to have_received(:perform_later).exactly(3).times
  end
end
```
Run this test and you should again see an error saying it can't find the expected class:
```
NameError:
  uninitialized constant ModularImporter
```

**Note:** You can see [the changes we made in this section on github](https://github.com/RepoCamp/ucla2019/compare/importer_setup...simple_importer).

## For discussion:
1. What is `Hydra::AccessControls::AccessRight::VISIBILITY_TEXT_VALUE_PUBLIC`? Why use that instead of just saying "open"? What happens if you enter a different value?
2. What happens if a future version of our CSV file has the headings in a different order?
3. What happens if we want to attach more than one file per object?
4. Did the tests start running more slowly when you got to step 4? Why? 
5. What is the actor stack? What are some of the things that it does?
6. Can you identify the parts of an importer we talked about? Where is the:
  * top level kickoff? 
  * parser?
  * mapper?
  * record importer?
  * logger?