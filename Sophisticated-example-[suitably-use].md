# EntityGrid - Suitably use
Example how does the ideal use of EntityGrid looks like.

#### Advantages
* Loading grid options from NEON config
* Bootstrap form renderer
* Extending detail page

## Requirements
* Installed EntityGrid (check READ.ME)

## Presenter setup
In our situation, we use abstract presenter @EntityPresenter, which extends our @BasePresenter

`namespace App\AdminModule\Presenters;`

`use App\Common\Controls\BootstrapFormRenderer;`
`use Jax_p\EntityGrid\EntityGrid;`

`abstract class EntityPresenter extends BasePresenter {`

    `protected $grid_options;`
    
    `private $neon;`
    `protected $item;`
    
    `public function __construct() {`
        `parent::__construct();`
        `$this->neon = new \Nette\Neon\Neon;`
    `}`

    `public function startup() {`
        `parent::startup();`
        `$this->grid_options = $this->neon->decode(file_get_contents(__DIR__.'/../../config/grid/'.$this->name.'.neon'));`
    `}`

    `/**`
     `* @param int $page`
     `*/`
    `public function renderDefault($page = 1) {`
        `$this->template->page = $page;`
    `}`

    `/**`
     `* @param $id`
     `*/`
    `public function renderDetail($id) {`
        `$this->template->item = $this->item = $this->model->get($id)->fetch();`
    `}`

    `/**`
     `* Sets variable and redraws control`
     `* @param $var`
     `* @param $val`
     `*/`
    `public function handleSetVariable($var, $val) {`
        `$this->template->$var = $val;`
        `$this->redrawControl();`
    `}`

    `/**`
     `* @return EntityGrid`
     `*/`
    `protected function createComponentEntityGrid() {`
        `$form_renderer = new BootstrapFormRenderer();`
        `$control = new EntityGrid($this->model, $this->grid_options, $this->_session, $form_renderer);`
        `return $control;`
    `}`

`}`