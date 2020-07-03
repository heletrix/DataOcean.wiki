Welcome to the DataOcean wiki!

Modal example 
````
import React, { useState } from 'react';
import { Button } from 'components/form-components';
import Modal from 'components/modals/Modal';

const ModalExamplesPage = () => {
  const [showModal, setShowModal] = useState(false);

  const onHide = () => {
    setShowModal(false);
  };

  return (
    <>
      <Button
        toggleModal="#basic-modal-preview"
        onClick={() => setShowModal(true)}
      >
        Show modal
      </Button>
      <Modal
        id="basic-modal-preview"
        show={showModal}
        onHide={onHide}
        size="sm"
        closeButton
      >
        <div className=" p-10 text-center">
          This is totally awesome blank modal!
        </div>
      </Modal>
    </>
  );
};
export default ModalExamplesPage;
````