# EntityGrid - Suitably use
Example how does the ideal use of EntityGrid looks like.

#### Advantages
* Loading grid options from NEON config
* Bootstrap form renderer
* Extending detail page

## Requirements
* Installed EntityGrid (check READ.ME)

## Model setup
Grid is using some default functions to get and save values from/to database table. These function should be included in your model too (or you can overload it with your own functions).

For our example, we will create **ArticleModel** (usually placed at `App/Model`)
```php
class ArticleModel
{
    use \Nette\SmartObject;
    protected $table = 'article';

    /**
     * @var \Nette\Database\Context
     */
    protected $database;

    /**
     * Database Context needed to manipulate with database
     * @param \Nette\Database\Context $database
     * @internal param \Nette\Database\Context $database
     */
    public function __construct(\Nette\Database\Context $database)
    {
        $this->database = $database;
    }

    /**
     * This method is being used by EntityGrid
     * @return \Nette\Database\Table\Selection
     */
    public function getAll()
    {
        return $this->database->table($this->table);
    }

    /**
     * This method is being used by EntityGrid
     * @param $id
     * @return \Nette\Database\Table\Selection
     */
    public function get($id)
    {
        return $this->getAll()->where('id', $id);
    }

    
    /**
     * This method is being used by EntityGrid
     * @param array|\Nette\Utils\ArrayHash $data
     * @return \Nette\Database\Table\ActiveRow|int
     */
    public function save(\Nette\Utils\ArrayHash $data)
    {
        if (isset($data['id'])) {
            $id = $data['id']; 
            unset($data['id']);
        } else unset($data['id']);

        if (isset($id)) {
            $row = $this->get($id)->fetch()->update($data);
            return $row->id;
        }

        $row = $this->insert($data);
        return $this->database->getInsertId();
    }

    /**
     * This method is being used by EntityGrid
     * @param int $id
     * @return boolean
     */
    public function delete($id)
    {
        $item = $this->get($id);
        return $item ? $item->delete() : false;
    }
}
```

## Presenter setup
In our situation, we use abstract presenter @EntityPresenter, which extends our @BasePresenter. Than we are going to make ArticlePresenter with extends our abstract presenter.
#### Abstract @EntityPresenter (_You can just copy it_)
```php
namespace App\AdminModule\Presenters;

/* 
 * Replace BootstrapFormRenderer with your own renderer, for inspiration check:
 * https://github.com/nette/forms/blob/a0bc775b96b30780270bdec06396ca985168f11a/examples/bootstrap3-rendering.php 
 */
use App\Common\Controls\BootstrapFormRenderer;
use Jax_p\EntityGrid\EntityGrid;

/** In this situation, BasePresenter is your own presenter, which you use usually */
abstract class EntityPresenter extends BasePresenter {

    protected $grid_options;
    protected $item;
    protected $neon;
    
    public function __construct() {
        parent::__construct();
        /** We will need NEON for decoding our config */
        $this->neon = new \Nette\Neon\Neon;
    }

    public function startup() {
        parent::startup();
        /** Loads config based on $this->name */
        $this->grid_options = $this->neon->decode(file_get_contents(__DIR__.'/../../config/grid/'.$this->name.'.neon'));
    }

    /**
     * @param int $page
     */
    public function renderDefault($page = 1) {
        /** We need to have $page in template, because we will pass it to the grid */
        $this->template->page = $page;
    }

    /**
     * @param $id
     */
    public function renderDetail($id) {
        /** We need to have $item in template, because we will pass it to the form */
        $this->template->item = $this->item = $this->model->get($id)->fetch();
    }

    /**
     * Creates component, with BootstrapForm renderer
     * @return EntityGrid
     */
    protected function createComponentEntityGrid() {
        $form_renderer = new BootstrapFormRenderer();
        $control = new EntityGrid($this->model, $this->grid_options, $this->_session, $form_renderer);
        return $control;
    }
}
```

#### Final ArticlePresenter (for example - create your own for your needs)
```php
namespace App\AdminModule\Presenters;

final class ArticlePresenter extends EntityPresenter
{

    /** @var \App\Models\ArticleModel */
    protected $model; // we need to overload the $model variable, which is going to be passed to the grid

    /** this is how ours NEON config is named => admin.article.neon */
    public $name = 'admin.article';

    /** current entity, same name as the table name */
    public $entity = 'article';

    public function __construct(\App\Models\ArticleModel $model) {
        parent::__construct();
        $this->model = $model; // Set model, let the grid knows which data model we re using
    }
}
```
## Config setup
Depends on path (in this situation app/config/grid/admin.article.neon) place your NEON file on the right place with right name.
#### Example config for articles
```sql
key: id         # what's the primary key
name: article   # what's the name, usually table name 
create: true    # Can user create new rows?
items:          
    id:                   # Key is the NAME OF THE COLUMN
        name: ID          # What should be written in head of table? (title/name of column)
        input: integer    # Type (date/integer/text)
        link: true        # Clickable? (Can I get through click to the detail of entity)
    title:
        name: Name of article
        input: text
        editable: true    # Can it be edited by Detail form?
    created:
        name: Created
        input: date       # Dates automaticly creates input for "Created_to" to have ability to search "from" date "to" date
    article_log:
        name: Log
        input: false
        related: count    # Joins table by key (article_log = table name), 'count' means it will count rows in joined table
```

## Template setup
#### Default.latte of Articles
```latte
{block content}
   {control entityGrid $page}
{/block}
```
Hooray! Our grid is successfully created and rendered. Now we need (if we want to) define what to call on detail page to be able to edit each entity.

#### Detail.latte of Articles
```latte
{block content}
   {control entityGrid:detail $item}
{/block}
```