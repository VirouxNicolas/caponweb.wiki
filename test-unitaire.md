# Présentation Test Unitaires 

## Test unitaire sur la validation de notre formulaire "Inscription au compétion international"

`<?php
use PHPUnit\Framework\TestCase;

include "caponweb/inc/internationalForm.php";

class InternationalFormTest extends TestCase {

    /**
     * Verifie que la méthode validateFormInternational() retourne true dans le cas où
     * nom = 'test'
     * prenom = 'test'
     * nationalite = 'belge'
     * license = 'P3'
     * categorie = 'F2A'
     * email = 'test@hotmail.com'
     * banquet = 2
     * message = 'est-ce que cela va marcher'
     * *
     * @return void
     */
    public function testvalidateParam(){
        $form = new InternationalForm; //  setUp

        $result = $form->validateFormInternational('test', 'test', 'belge', 'P3', 'F2A', 'test@hotmail.com', 2, 'est-ce que cela va marcher');

        $this->assertSame(true, $result );   // Assert
    }

    /**
     * Verifie que la méthode validateFormInternational() retourne false dans le cas où
     * nom = null
     * prenom = null
     * nationalite = null
     * license = null
     * categorie = null
     * email = null
     * banquet = null
     * message = null
     * *
     * @return void
     */
    public function testvalidateNotParam(){
        $form = new InternationalForm;

        $result = $form->validateFormInternational('null','null','null','null','null','null','null','null');

        $this->assertSame(true, $result );
    }

    /**
     * Verifie que la méthode validateFormInternational() retourne true dans le cas où
     * nom = 'test'
     * prenom = 'test'
     * nationalite = 'belge'
     * license = 'P3'
     * categorie = 'F2A'
     * email = null
     * banquet = 2
     * message = 'est-ce que cela va marcher'
     * *
     * @return void
     */
    public function testvalidateNotEmail(){
        $form = new InternationalForm;

        $result = $form->validateFormInternational('test', 'test', 'belge', 'P3', 'F2A', 'null', 2, 'est-ce que cela va marcher');

        $this->assertSame(false, $result );
    }

    /**
     * Verifie que la méthode validateFormInternational() retourne true dans le cas où
     * nom = 'test'
     * prenom = 'test'
     * nationalite = 'belge'
     * license = 'P3'
     * categorie = 'F2A'
     * email = 'test'
     * banquet = 2
     * message = 'est-ce que cela va marcher'
     * *
     * @return void
     */
    public function testvalidateEmailFormat(){
        $form = new InternationalForm;

        $result = $form->validateFormInternational('test', 'test', 'belge', 'P3', 'F2A', 'test', 2, 'est-ce que cela va marcher');

        $this->assertSame(false, $result );
    }

    /**
     * Verifie que la méthode validateFormInternational() retourne true dans le cas où
     * nom = null
     * prenom = 'test'
     * nationalite = 'belge'
     * license = 'P3'
     * categorie = 'F2A'
     * email = 'test'
     * banquet = 2
     * message = 'est-ce que cela va marcher'
     * *
     * @return void
     */
    public function testvalidateName(){
        $form = new InternationalForm;

        $result = $form->validateFormInternational('null', 'test', 'belge', 'P3', 'F2A', 'test', 2, 'est-ce que cela va marcher');

        $this->assertSame(false, $result );
    }


}`