1) #[actix_web::main](func) -> actix_web::rt::System::new(func_name).block_on(async move { func_body })

2) In actix_rt:

    `use crate::{`
        `builder::{Builder, SystemRunner},`
        `worker::Worker,`
    `};`
 
    
    `#[derive(Clone, Debug)]`
    `pub struct System {`
        `id: usize,`
        `sys_tx: mpsc::UnboundedSender<SystemCommand>,`
        `// TODO: which worker is this exactly`
        `worker: Worker,`
    `}`

    `#[allow(clippy::new_ret_no_self)]`
    `pub fn new(name: impl Into<Cow<'static, str>>) -> SystemRunner {`
        `Self::builder().name(name).build()`
    `}`

    `pub fn builder() -> Builder {`
        `Builder::new()`
    `}`

    
    